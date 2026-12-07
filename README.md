# Clínicas Lucrativas Backup — site público

Site estático do aplicativo **Clínicas Lucrativas Backup**, usado para completar
o Branding (página inicial, política de privacidade e termos de uso) da tela de
consentimento OAuth do projeto Google Cloud de mesmo nome.

O aplicativo é uma ferramenta de uso pessoal: usa o rclone para enviar backups
criptografados (GPG AES256) da infraestrutura de automação do titular para o
Google Drive dele, com o escopo `drive.file` (só acessa os arquivos que o
próprio aplicativo criou). Não há dados de pacientes, não há coleta de dados
de terceiros, não há anúncios nem rastreamento.

## Arquivos

- `index.html` — página inicial: o que o aplicativo faz e o que ele não faz.
- `privacidade.html` — política de privacidade.
- `termos.html` — termos de uso.

## Publicação (GitHub Pages)

O site é publicado com o GitHub Pages a partir da branch `main`, na raiz do
repositório:

- https://brunomaarcel.github.io/clinicas-lucrativas-backup/
- https://brunomaarcel.github.io/clinicas-lucrativas-backup/privacidade.html
- https://brunomaarcel.github.io/clinicas-lucrativas-backup/termos.html

Para habilitar: no repositório, **Settings → Pages → Build and deployment →
Deploy from a branch → branch `main`, pasta `/ (root)`**.

## Segurança

Nenhum segredo neste repositório: sem credenciais, tokens, senhas, chaves,
endereços de servidor ou dados de pacientes.
