---
tags: [sofae, projetos, simanplay]
cor: "#FF8A1A"
emoji: 🛋️
tipo: projeto
status: ativo
---

# 🛋️ Sofae

Player de IPTV com a marca própria do Jacques. Nasceu como marca
white-label do [[simanplay-iptv]] e virou produto de loja.

- Domínio: `sofae.com.br` (Registro.br). E-mail da marca: ver Gmail `sofaeapp.tv`.
- Pacote Android: `com.sofae.app`
- Visual: laranja `#FF8A1A`, fundo `#1A0B33`, superfície `#2E1F4D`, tema 6.
- Contato público nas lojas e na política: `akitemtech@gmail.com`.

## As quatro versões do Sofae (nov/2026)

| Versão | Onde está o código | Para quem | Estado |
|---|---|---|---|
| **APK direto (painel)** | `main` do `simanplay-iptv-app`, gerado pelo `build_apk.yml` (tag `apk-sofae-N`) | clientes de revendedor, com licença/MAC/PIX | intocado |
| **Loja (Play + Amazon)** | branch `sofae-loja` | público geral, **grátis, só player** | em revisão nas duas lojas |
| **Windows + APK de teste** | branch `sofae-windows` | testes no PC | funcionando |
| **Web** | `/root/sofae-webapp` → Vercel (`app.sofae.com.br`) | navegador | filmes/séries ok, ao vivo manda para o app |

Regra que valeu o mês inteiro: **nada na `main`, nos workflows existentes,
nem no painel/backend** sem autorização explícita. Tudo em branch própria.

## Versão de loja (`sofae-loja`)

- Base: `feature/sofae-release` + merge da `sofae-windows`.
- Tudo atrás de `Loja.play` (constante): o APK do painel não muda.
- **Removido na loja:** LicenseGate, teste grátis, bloqueio por tempo, tela do
  aparelho (MAC/chave/QR), "assistindo agora", atualizador de APK,
  `REQUEST_INSTALL_PACKAGES`, aba **Jogos** (canais pagos = risco de recusa).
- Abre direto em **Xtream / URL M3U** + botão **"Ver demonstração (filmes
  livres, sem lista)"** (filmes da Blender Foundation, CC BY, pelo Wikimedia
  Commons; créditos na tela de detalhes).
- Versão `1.1.0`, `versionCode = 1000 + run_number` (primeira: **1003**).
- Workflow `.github/workflows/sofae-loja.yml` + `conferir-loja.py`: o build
  **falha sozinho** se o pacote, a versão ou o certificado não baterem, se
  houver permissão proibida ou texto de pagamento no `libapp.so`.
- Artifacts: `Sofae-Loja-AAB` (Play) e `Sofae-Loja-APK-Amazon`.
- Assinatura: mesma chave de envio do painel, pelos secrets
  `KEYSTORE_BASE64` / `KEYSTORE_PASSWORD` / `KEY_ALIAS` (valores no GitHub).

## Versão Windows (`sofae-windows`)

- Workflow `.github/workflows/sofae-windows.yml` (só push na branch,
  `windows-latest`, sem secrets). Marca aplicada por `sed` só no CI.
- Gera `Sofae-Windows.zip` (≈33 MB, com DLLs do VC++) e `Sofae-APK-Teste`
  (`com.sofae.app.teste`, assinatura de debug).
- Player: media_kit/libmpv — toca HLS e `.ts` ao vivo no Windows.
- Testado: canais, filmes e séries tocam direto do PC (como o Zuxo).
- Versão visível no app: "Sofae v1.0.0+N".
- Aviso de nova versão lê `https://app.sofae.com.br/windows-version.json`.
- **Instalador público (desde 19/11):** cada push na `sofae-windows` gera `Sofae-Setup.exe`
  (Inno Setup, por usuário, sem admin) e republica a release fixa `sofae-windows`
  (`--latest=false`). Link que não muda:
  `https://github.com/Jacao010706/simanplay-iptv-app/releases/download/sofae-windows/Sofae-Setup.exe`
- Sem assinatura digital: Edge/SmartScreen avisa ("normalmente não é baixado"). Cliente usa
  a setinha ao lado de "Excluir" → **Manter mesmo assim**; depois "Mais informações" →
  **Executar assim mesmo**. Some com Microsoft Store ou certificado de código.

### Melhorias feitas na `sofae-windows` (valem para todas as plataformas)

1. User-Agent `VLC/3.0.20 LibVLC/3.0.20` no player e na API.
2. Uma chamada `get_live_streams` por tipo (antes: 1 por categoria, ~51 seguidas).
3. Conta recusada (`auth 0`) vira mensagem clara; **erro nunca mostra URL/usuário/senha**.
4. Uma tentativa por fonte, 3 s entre fontes (contas de 1 conexão).
5. Ao Vivo só com canais: filtro por `stream_type` + categorias da API.
   M3U com credenciais usa a API Xtream; M3U sem credenciais descarta
   `/movie/`, `/series/` e arquivos de vídeo. Ver [[armadilhas/m3u-mistura-vod]].
6. Aba Jogos com **plano B**: monta os jogos a partir da lista do cliente
   (eventos com data + grade `xmltv.php`), escudos via TheSportsDB, sem placar.
   Ver [[decisoes/2026-11-15-jogos-plano-b]].

> As melhorias **não** estão na `main`. Levar para as outras marcas só
> depois de testar marca por marca.

## Web (`app.sofae.com.br`)

- HTML/JS/CSS puro em `/root/sofae-webapp` (no VPS), deploy com `vercel --prod`
  de dentro da pasta. Projeto Vercel `sofae-web` (conta `akitemtech-3632`).
- Service worker: subir a versão (`sofae-vN`) a cada deploy de JS. Ver
  [[armadilhas/service-worker-cache]]. Em 14/11: `sofae-v8`.
- Filmes e séries tocam. **Canais ao vivo** do provedor de teste nunca vão
  tocar no navegador: ver [[armadilhas/iptv-bloqueia-datacenter]].
  Depois de 20 s ou de falhar, mostra mensagem + botão "Baixar o app Sofae"
  (`APP_DOWNLOAD_URL` em `js/app.js`, hoje aponta para `sofae.com.br`).
- Logs do player só com `localStorage.sofaeDebug = '1'`.

## TV Samsung e LG pelo Media Station X (26/11/2026)

O Sofae roda nas Smart TVs **sem app próprio na loja**: o cliente instala o **Media Station X**
(MSX, app "white label" gratuito, lojas Samsung e LG), vai em *Settings → Start Parameter → Setup*,
ativa o **cadeado** (HTTPS) e digita `sofae.com.br`. Mesmo caminho usado pelo Zuxo (`zplay.top`).

- **Arquivos** (repo `sofae-site`, pasta `msx/`): `start.json` → `sofae.html` (plugin de interação,
  código ES5 por causa de TV antiga); `testes.json` e `menu.json` são da prova de conceito.
  O MSX busca `https://<servidor>/msx/start.json`. `vercel.json` libera CORS em `/msx/*`.
- **Licença:** usa o mesmo sistema do app Android (`/license/register` com `platform: msx`,
  **7 dias grátis**, depois renovação). Sem mudança no backend.
- **Lista:** pelo celular em `ativar.sofae.com.br` (código + chave mostrados na TV) **ou** pelo
  **teclado na tela** (Servidor/Usuário/Senha → `POST /license/device/playlists`, fica na conta do aparelho).
- **Vídeo e catálogo vêm direto do provedor** (IP da casa do cliente); se o provedor falhar,
  tenta `/license/device/xtream` no servidor. Ao vivo: HLS ou TS (troca em *Minha conta*).
- **Telas:** Início, TV ao vivo, Filmes, Séries (temporadas/episódios), Minha conta. Fundo escuro
  `img/tv-fundo.jpg` e logo do Sofae.
- **Testado** na LG LJ600B (2017, webOS 3.5): canal ao vivo, filme e série tocaram.
  Vídeos de teste estrangeiros (MP4 e ao vivo da Akamai) falharam no player dessa TV — não representam as listas IPTV.
- **Site:** blocos Samsung/LG em "Disponível em" e cartão "TV Samsung e LG" em "Como instalar".
- **Pendente:** confirmar com o autor do MSX se o uso comercial é permitido; reinstalar o MSX pode
  gerar novo período de teste quando a TV não informa um identificador fixo.

## Login do painel e das TVs (verificado 28/11)

- O backend **não usa `JWT_SECRET`**: o login do painel é token aleatório em memória (`_active_tokens` em `main.py`).
  Reiniciar o backend derruba as sessões do painel, não os apps.
- O token das TVs com login (app LG) é HMAC em `tv_session.py`: usa `TV_TOKEN_SECRET`; sem ela, deriva de
  `DATABASE_URL` + `ADMIN_PASSWORD`. Trocar a senha do banco ou do admin derruba essas TVs → criar `TV_TOKEN_SECRET` fixo antes.

## DNS próprio do revendedor (no ar em 28/11)

- Painel da revenda → **Meu DNS**: campo `http(s)://host[:porta]`, botões "Aplicar aos meus clientes atuais"
  e "Voltar ao DNS do fornecedor". Admin vê a coluna "DNS próprio" em Revendedores.
- Backend: `Reseller.custom_dns`; `PATCH /resellers/me/dns`, `POST .../dns/aplicar`, `POST .../dns/restaurar`.
  Cliente criado por painel externo sai com o DNS da revenda (herda da revenda de cima; **nunca do admin**).
  Só mexe em listas de clientes de painel externo; listas cadastradas à mão ficam como estão.
- O app, o painel e o MSX já aceitavam qualquer servidor: o DNS precisa apontar (A/CNAME, sem proxy Cloudflare)
  para o fornecedor, e o fornecedor precisa liberar o domínio.
- Merges: backend `51574b3`, painel `9a21170`.

## Lojas

Ver [[sistemas/lojas-de-apps]].

## Pendências

- [x] Amazon Appstore no ar (versão 1011, aprovada 25/11): https://www.amazon.com/dp/B0HRJ7X68T
- [ ] Google Play: revisão do Android TV + AAB 1009; depois enviar o 1011
- [ ] Media Station X: resposta do autor sobre uso comercial
- [x] DNS próprio do revendedor (28/11)
- [x] Sessões de admin e revenda separadas no mesmo navegador (merge `11d98ed`, 30/11): token escolhido por área em `getToken()` (lib/api.ts); "Entrar como @slug" na visão do admin. Antes, a visão do admin podia mostrar dados de outra revenda (id/token velho no navegador) — o backend sempre filtrou certo para o revendedor logado.
- [x] Painel usável no celular (merge `8328329`, 02/12): `app/components/TabelaResponsiva.tsx` (tabela vira cartão abaixo de 640px, ações no fim do cartão), menu em gaveta abaixo de 768px. Telas novas com tabela: usar `<TabelaResponsiva>`.
- [x] APK do site com id próprio **`com.sofae.tv`** (02/12). Lojas continuam `com.sofae.app`.
  - Backend: `app_id.MIGRACOES_ID` (7: com.sofae.app→com.sofae.tv), `white_labels.application_id_anterior`, merge `2c194fd`.
  - **Ponte**: APK `com.sofae.app` build 154 (`apk-sofae-154`, campos `ponte_*`, merge backend `9649fdc`) entregue pelo atualizador
    a quem tem o APK antigo; o app (merge `8ebd0c8`, branch `aviso-migracao`) mostra "O Sofae mudou! Instalar" e baixa o `com.sofae.tv`
    (confere sha256 + certificado), depois oferece remover o antigo. Licença igual (ANDROID_ID depende da chave, não do pacote).
  - **Nunca** levar o código de migração para a branch `sofae-loja` (a loja mandaria cliente instalar APK por fora).
  - Gerar nova ponte: `POST /resellers/7/whitelabel/gerar-ponte` (admin) ou `gh workflow run build_apk.yml` com application_id=com.sofae.app e ponte=true.
- [ ] **Ponte PAUSADA em 02/12** (`ponte_version_code = NULL` no white_label 7, direto no Postgres da Railway).
  Motivo: no celular do Jacques o app novo abriu com outro MAC — o app antigo tinha herdado, por backup do Android,
  a licença do Sofae da Play (mesmo pacote com.sofae.app). Correção em andamento: branch `migrar-licenca`
  (a ponte passa device_code+chave ao app novo; `/license/adotar`; backup desligado para a licença).
  Reativar só depois do teste: gerar ponte nova (grava os campos sozinha) ou `UPDATE white_labels SET ponte_version_code = 154 WHERE reseller_id = 7;`
- [ ] Capas menores (feitas só na `sofae-loja`) levar para a `main` do app (APK do site/TV/Fire Stick) — branch `layout-capas`
- [ ] Vega OS (Fire TV Stick 4K Select): parado; plano é Ubuntu no HD externo de 500 GB do outro PC para rodar o simulador do Vega SDK
- [ ] Depois de aprovado: trocar `APP_DOWNLOAD_URL` da web pelos links das lojas
- [x] Página de download do Sofae (19/11): `simanplay-iptv-admin-panel.vercel.app/baixar.html?brand=Sofae&cor=ff8a1a`
  → Android/Fire TV = APK white-label (`/api/dl/8794079`), Windows = `Sofae-Setup.exe`.
  Tabela `MARCAS` no `public/baixar.html` (painel, merge `049e820` autorizado). Outras marcas: links de sempre.
- [ ] Microsoft Store (MSIX assinado) para a versão Windows
- [x] Status de comerciante declarado no Play Console
- [ ] Separar o `applicationId` do APK direto (hoje igual ao da loja) — ver [[decisoes/2026-11-16-sofae-lojas-gratuito]]
- [x] Repositório público `Jacao010706/sofae-tmp`: decidido **manter** (28/11). Só tem `js/player.js` antigo, sem segredos; nada usa.
- [ ] Mesclar as melhorias da `sofae-windows` na `main` (com teste por marca)
- [ ] Aba Jogos com placar depende da API-Football voltar — ver [[sistemas/apifootball-relay]]
