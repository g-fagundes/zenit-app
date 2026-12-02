# Zenit — PWA para iPhone

Este pacote adapta o HTML original do Zenit para instalação como App Web (PWA).

## Publicar gratuitamente pelo iPhone

1. Extraia `zenit-ios-pwa.zip` no app Arquivos.
2. Entre em https://github.com e crie um repositório **Public** chamado `zenit`.
3. No repositório, use **Add file → Upload files** e envie todos os itens desta pasta:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - pasta `icons` (com os dois PNGs)
4. Abra **Settings → Pages**.
5. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
6. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/zenit/`.
7. Abra esse endereço no Safari do iPhone → Compartilhar → **Adicionar à Tela de Início**.
8. Se aparecer a opção **Abrir como App Web**, deixe ativada e toque em **Adicionar**.

## Observações importantes

- A primeira abertura precisa de internet para baixar a aplicação e ativar o cache offline.
- Depois da primeira carga, o núcleo do app fica disponível offline. A fonte Urbanist é carregada do Google Fonts quando houver internet; sem conexão, entram as fontes de sistema.
- Os dados e marcações do Zenit continuam salvos no armazenamento local do navegador/aplicativo neste iPhone. Eles não sincronizam automaticamente com outros aparelhos. Evite apagar os dados do site se quiser preservá-los.
- Esta versão é uma PWA, não um binário nativo publicado na App Store.
- Para publicar na App Store futuramente, será necessário empacotar com uma solução como Capacitor, compilar/assinar com acesso a macOS/Xcode ou serviço compatível e aderir ao Apple Developer Program (US$ 99/ano).

## Alterações técnicas feitas

- Mantido o HTML, CSS e JavaScript originais do Zenit.
- Adicionado `manifest.json`, ícones PWA/iOS e metadados de instalação.
- Adicionado registro do Service Worker e cache básico do app para uso offline.
