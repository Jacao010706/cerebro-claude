---
tags: [armadilhas, vercel]
---

# Preview da Vercel dá 404 DEPLOYMENT_NOT_FOUND

## Sintoma
Link montado no padrão `https://<projeto>-git-<branch>-<time>.vercel.app` abre
"404 DEPLOYMENT_NOT_FOUND", mesmo com o deploy da branch pronto.

## Causa
O subdomínio passa de 63 caracteres e a Vercel encurta o nome (com um hash).
Ex.: `simanplay-iptv-admin-panel-git-painel-celular-jacao010706s-projects` é longo demais.

## Solução
Pegar o link do deploy no status do commit no GitHub (`gh api repos/<dono>/<repo>/commits/<sha>/statuses`,
campo `target_url`) ou em Vercel → Deployments, e clicar em **Visit**.
