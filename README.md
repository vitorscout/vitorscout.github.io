# Portfólio de análises · Vitor Scout

Site estático: abre direto no navegador, sem instalar nada.

```
index.html                  início, análises, dashboard, projetos, sobre e contato
dashboard-liga-scout.html   dashboard completo do jogador de demonstração
assets/                     estilo, scripts dos gráficos, logo e foto
dados/cases.js              lista de Reels (um item = um card)
dados/demo_jogador.js       dados do dashboard (gerado pelo script)
scripts/gerar_demo_liga_scout.py
```

## Adicionar uma análise nova
Abra `dados/cases.js` e acrescente uma linha:
```js
{ jogador: "Nome", url: "https://www.instagram.com/reel/CODIGO/" },
```

## Trocar o jogador da demonstração
```powershell
python portfolio/scripts/gerar_demo_liga_scout.py 19
```
Troque `19` pelo `id_jogador`. Os números vêm sozinhos, mas os textos de resumo, encaixe e conclusão
em `assets/dashboard.js` foram escritos para o jogador 19 e precisam ser revistos.

## Ver no computador
```powershell
python -m http.server 8765 --directory portfolio
```
Depois abra http://localhost:8765

## Publicação
No ar em https://vitorscout.github.io (repositório `vitorscout/vitorscout.github.io`, organização gratuita no GitHub).
Para atualizar: commit e push nesta pasta. O site muda em cerca de 40 segundos.
O endereço antigo, vcunha71.github.io, só redireciona para o novo.
