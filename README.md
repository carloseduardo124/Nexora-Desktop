# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64, desenvolvido em Go e Win32.

## V0.5.7

- CPU medida com `GetSystemTimes` em intervalo fixo de 2 segundos; o desenho da interface não realiza amostragens. Mover o mouse não dispara novas leituras.
- Média móvel curta para estabilizar o indicador de CPU e evitar oscilações causadas por amostras irregulares.
- Navegação e cartões com ícones vetoriais desenhados pelo próprio aplicativo, rótulos alinhados e hierarquia tipográfica consistente.
- Indicadores CPU/RAM com barras visuais e estados indisponíveis claramente identificados.
- Instalador grava primeiro em arquivo temporário e usa substituição atômica, preservando a versão existente se a gravação falhar.
- Atualizador mantém rollback, valida o SHA-256 do binário antes de instalar e remove o backup temporário somente depois de confirmar a nova execução.
- Limpeza conservadora remove somente pastas antigas identificadas como Nexora, mescla backups válidos e preserva dados danificados, desconhecidos ou pertencentes ao usuário.

## Testes feitos

- `go test ./metrics` — casos de CPU ociosa, total, zero, reset de contadores e uso intermediário.
- `GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go vet .`
- `GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go vet ./installer`
- Compilação do aplicativo e do instalador para Windows x64.

A compilação e os testes de lógica foram executados neste ambiente. A validação visual e funcional final deve ser feita no Windows do usuário, especialmente para confirmar os valores de CPU do equipamento.

## Atualização pelo aplicativo

A Central de Atualizações consulta a Release mais recente deste repositório. Ao encontrar uma versão superior, baixa o executável, verifica seu SHA-256 e oferece a instalação. O processo auxiliar fecha o aplicativo, troca o executável e tenta abrir a nova versão; se a inicialização falhar, tenta restaurar a versão anterior.

## Build e publicação

O workflow `.github/workflows/release.yml` restaura o pacote-fonte dividido em `source_bundle.part1.b64` até `source_bundle.part8.b64`, executa testes e vet, compila os executáveis Windows x64 e publica os ativos:
- `NexoraDesktop.exe`
- `NexoraInstaller.exe`
- `SHA256SUMS.txt`

Para publicar uma próxima versão, atualizar o pacote-fonte, suas partes, o `VERSION` e o README. O workflow publicará a Release pelo número do arquivo VERSION.
