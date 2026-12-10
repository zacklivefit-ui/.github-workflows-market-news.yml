[market-news.yml](https://github.com/user-attachments/files/36130043/market-news.yml)
# .github-workflows-market-news.yml
Automated stock market monitoring and financial news alerts for Discord.
name: Market Intelligence
on:
  workflow_dispatch:
  schedule:
    - cron: '7,22,37,52 * * * *'
permissions:
  contents: write
concurrency:
  group: market-news
  cancel-in-progress: false
jobs:
  news:
    runs-on: ubuntu-latest
    timeout-minutes: 4
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
      - name: Check public feeds and post new headlines
        env:
          DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
        run: |
          python3 - <<'PY'
          import hashlib, json, os, time
          from pathlib import Path
          from urllib.request import Request, urlopen
          from urllib.error import HTTPError, URLError
          import xml.etree.ElementTree as ET

          feeds = {
              'Federal Reserve': 'https://www.federalreserve.gov/feeds/press_all.xml',
              'Bureau of Labor Statistics': 'https://www.bls.gov/feed/bls_latest.rss',
              'SEC': 'https://www.sec.gov/news/pressreleases.rss',
          }
          webhook = os.environ['DISCORD_WEBHOOK']
          if not webhook:
              raise SystemExit('Missing DISCORD_WEBHOOK repository secret.')
          state = Path('market-news-state.json')
          seen = json.loads(state.read_text()) if state.exists() else {}
          def save():
              state.write_text(json.dumps(seen, indent=2, sort_keys=True) + '\n')
          def post(source, title, link):
              payload = {'username': 'Market Intelligence',
                         'embeds': [{'title': title[:256], 'url': link,
                                     'color': 3447003, 'footer': {'text': source}}],
                         'allowed_mentions': {'parse': []}}
              req = Request(webhook, data=json.dumps(payload).encode(),
                            headers={'Content-Type': 'application/json',
                                     'User-Agent': 'MarketIntelligence/1.0'})
              for attempt in range(3):
                  try:
                      with urlopen(req, timeout=15) as response:
                          return
                  except HTTPError as e:
                      if e.code == 429 and attempt < 2:
                          time.sleep(min(15, float(json.loads(e.read()).get('retry_after', 2))))
                      else:
                          raise RuntimeError(f'Discord HTTP {e.code}') from None
                  except URLError:
                      raise RuntimeError('Discord network error') from None
          errors = 0
          for source, url in feeds.items():
              try:
                  req = Request(url, headers={'User-Agent': 'Market Intelligence RSS reader (GitHub Actions)'})
                  with urlopen(req, timeout=15) as response:
                      root = ET.fromstring(response.read())
                  items = []
                  for node in root.findall('.//item') + root.findall('.//{http://www.w3.org/2005/Atom}entry'):
                      title = node.findtext('title') or node.findtext('{http://www.w3.org/2005/Atom}title')
                      link = node.findtext('link')
                      if not link:
                          element = node.find('{http://www.w3.org/2005/Atom}link')
                          link = element.get('href') if element is not None else None
                      if not title or not link or not link.startswith(('https://', 'http://')):
                          continue
                      stamp = node.findtext('pubDate') or node.findtext('{http://www.w3.org/2005/Atom}updated') or ''
                      key = hashlib.sha256((title + '\n' + link + '\n' + stamp).encode()).hexdigest()
                      items.append((key, title, link))
                  if not items:
                      raise ValueError('No valid feed items')
                  if source not in seen:
                      # First successful check: post only the newest headline.
                      key, title, link = items[0]
                      post(source, title, link)
                      seen[source] = [item[0] for item in items]
                      save()
                  else:
                      known = set(seen[source])
                      for key, title, link in reversed(items):
                          if key not in known:
                              post(source, title, link)
                              known.add(key)
                              seen[source].append(key)
                              save()
                              time.sleep(0.6)
                      seen[source] = list(dict.fromkeys(seen[source]))[-2000:]
                      save()
                  print(f'{source}: checked successfully')
              except Exception as e:
                  errors += 1
                  print(f'{source}: failed ({type(e).__name__})')
          if errors:
              raise SystemExit(f'{errors} feed(s) failed; see source logs.')
          PY
      - name: Save posted headline history
        if: always()
        run: |
          if [ -f market-news-state.json ]; then
            git config user.name 'github-actions[bot]'
            git config user.email '41898282+github-actions[bot]@users.noreply.github.com'
            git add market-news-state.json
            if ! git diff --cached --quiet; then
              git commit -m 'Update market news history'
              git push
            fi
          fi
