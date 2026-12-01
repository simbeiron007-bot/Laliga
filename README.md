# Laliga
Apostas
name: Atualizar dados
on:
  schedule:
    - cron: '0 */6 * * *'
  workflow_dispatch:
permissions:
  contents: write
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Descarregar CSV
        run: |
          y=$(date +%Y); m=$(date +%-m)
          if [ $m -ge 7 ]; then a=$y; else a=$((y-1)); fi
          s=$(printf "%02d%02d" $((a%100)) $(((a+1)%100)))
          mkdir -p data
          curl -fsSL -A "Mozilla/5.0" "https://www.football-data.co.uk/mmz4281/$s/SP1.csv" -o data/SP1.csv
          curl -fsSL -A "Mozilla/5.0" "https://www.football-data.co.uk/fixtures.csv" -o data/fixtures.csv || true
      - name: Guardar alterações
        run: |
          git config user.name "bot"
          git config user.email "bot@users.noreply.github.com"
          git add data
          git diff --cached --quiet || (git commit -m "Atualizar dados" && git push)
