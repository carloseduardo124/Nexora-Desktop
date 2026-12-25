# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64, escrito em Go e Win32.

## Código-fonte e build

O código-fonte é mantido no arquivo compactado em partes `source_bundle.part*.b64`. O workflow `.github/workflows/release.yml` junta as partes, restaura os fontes e compila os executáveis em um runner Windows.

## Publicar uma versão

1. Atualize o número em `VERSION` no arquivo-fonte compactado.
2. Atualize o pacote-fonte e suas partes base64.
3. Envie os arquivos para a branch `main`.
4. Abra **Actions → Build and publish Nexora → Run workflow**.
5. Aguarde o build e confirme a Release em **Releases**.

O workflow publica estes ativos:
- `NexoraDesktop.exe`
- `NexoraInstaller.exe`
- `SHA256SUMS.txt`

## Canal de atualização

O aplicativo consulta a Release mais recente em:

`https://api.github.com/repos/carloseduardo124/Nexora-Desktop/releases/latest`

Ele baixa `NexoraDesktop.exe`, compara o SHA-256 com `SHA256SUMS.txt` e só oferece a instalação após a validação. O atualizador fecha o processo principal, troca o executável com cópia de retorno e tenta iniciar a nova versão.

## Versão inicial

A V0.5.4 é a primeira versão preparada para o novo repositório. Instalações anteriores precisam receber a V0.5.4 pelo instalador uma única vez; depois disso, as próximas versões podem ser instaladas pela central **Atualizações**.

As áreas do aplicativo ainda marcadas como "em desenvolvimento" não são consideradas recursos concluídos. Teste a instalação e a atualização em Windows real antes de distribuição ampla.
