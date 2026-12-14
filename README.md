# Renovação de Sessão — Select Build

Ferramenta de computador (Mac/Windows) para renovar a sessão de login do
"Meu Dinheiro" usada pelo robô do Robô Select. Não é preciso saber
programar nem usar o Terminal — é só descarregar e executar.

## Para quem vai usar

1. Descarrega o ficheiro da tua plataforma na página **"Renovar sessão"**
   do dashboard do Robô Select. Os ficheiros estão no Google Drive da
   Select Build e só abrem com uma conta da organização (se o Drive
   avisar que não consegue verificar vírus, escolhe "Descarregar mesmo
   assim").
   - **Mac:** `RenovarSessaoSelectBuild-mac.zip`
   - **Windows:** `RenovarSessaoSelectBuild-windows.exe`
2. **Mac:** dá duplo-clique no `.zip` para descomprimir; aparece o
   ficheiro `RenovarSessaoSelectBuild` (ícone de terminal preto). Clica
   com o botão direito → "Abrir". No macOS 15 ou mais recente, se o Mac
   bloquear, vai a **Definições do Sistema → Privacidade e Segurança** e
   carrega em **"Abrir mesmo assim"**. **Windows:** duplo-clique directo
   no `.exe` e, no aviso, "Mais informações" → "Executar mesmo assim".
   Os avisos são normais: a ferramenta ainda não tem assinatura digital
   paga.
   - Nota técnica: o `.zip` no Mac não é só conveniência — é o que
     preserva a permissão de executar do ficheiro. Um download directo
     (sem zip) perde essa permissão e o Mac abre o ficheiro como texto
     em vez de o correr.
3. Vai abrir uma janela de terminal e, a seguir, uma janela de browser.
4. Faz login no Meu Dinheiro com o **formulário de Email + Senha**
   (não uses o botão "Entrar com a Google" — esse é bloqueado). Se for
   pedido um código de confirmação por email, vê-o noutro browser ou no
   telemóvel — não abras o Gmail dentro desta janela.
5. Quando já estiveres dentro da app do Meu Dinheiro, volta ao terminal
   e prime **Enter**. A ferramenta envia a nova sessão para a app do
   Robô Select e mostra "✅ Sessão renovada com sucesso!".

## Publicar uma versão nova (para quem mantém a ferramenta)

1. Criar uma tag `vX.Y.Z` — o GitHub Actions compila e cria a Release.
2. Descarregar da Release o `-mac.zip` e o `-windows.exe`.
3. No Google Drive, em cada ficheiro: **"Gerir versões" → "Carregar nova
   versão"**. Assim os links usados pelo dashboard não mudam.

## Como funciona (nota técnica)

- Escrita em Python + [Playwright](https://playwright.dev/).
- Na primeira execução, descarrega o Chromium (~150 MB) para uma pasta
  própria e persistente no computador do utilizador — só acontece uma
  vez.
- Abre esse Chromium em modo visível para o login manual.
- Depois de detectar o login, extrai os cookies de sessão
  (`context.storage_state()`) e envia-os por HTTPS para o endpoint
  `PUT /sessao` da API do Robô Select, autenticado com uma chave de
  âmbito estreito (só permite substituir a sessão guardada — nada
  mais).
- Compilada com [PyInstaller](https://pyinstaller.org/) num único
  executável, para Mac e Windows, via GitHub Actions (ver
  `.github/workflows/build.yml`).

## Compilar localmente (opcional)

O código-fonte tem um marcador (`__SESSAO_UPLOAD_KEY_PLACEHOLDER__`) em
vez da chave real — o valor verdadeiro só existe como *secret*
encriptado do GitHub Actions e é injectado automaticamente durante a
compilação em CI (ver `.github/workflows/build.yml`). Uma compilação
local sem essa substituição gera um executável que falha com 401 ao
tentar enviar a sessão — normal, é só para testar o resto do fluxo.

```bash
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install pyinstaller
pyinstaller --onefile --console --name RenovarSessaoSelectBuild --collect-all playwright renovar_sessao.py
```

O executável fica em `dist/`.
