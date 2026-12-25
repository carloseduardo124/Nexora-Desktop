# Nexora Desktop

Aplicativo de personalização do Windows 10/11 x64, construído em Go e Win32.

## V0.5.6
- Navegação redesenhada com ícones vetoriais de largura fixa e rótulos alinhados.
- Tipografia, espaçamento, cabeçalhos e cartões padronizados em todas as áreas.
- Itens ainda em desenvolvimento ficam visualmente desativados e não se comportam como botões.
- Central de atualizações mantém uma ação principal clara, estado de verificação legível e validação SHA-256.

## Atualização pelo aplicativo
A Central de Atualizações consulta a última GitHub Release deste repositório. O cliente baixa o executável, valida o SHA-256 e oferece a instalação somente depois da conferência. Um processo auxiliar espera o fechamento da janela, substitui o executável e mantém uma cópia de retorno até confirmar que a nova versão permanece ativa. Se a validação falhar, tenta restaurar a versão anterior.

## Limpeza de versões antigas
Ao iniciar, o Nexora procura somente pastas legadas conhecidas em `%LOCALAPPDATA%` (`NexoraDesktop` e `NexoraDesktopV*`). Só processa pastas que contenham um executável com a identidade interna do Nexora. Remove os executáveis antigos, desinstaladores antigos, cópias `.previous` e temporários de atualização reconhecidos.

Backups JSON válidos são mesclados no backup ativo antes da remoção da cópia antiga. Backups danificados ou inacessíveis são preservados. Arquivos desconhecidos e dados do usuário ficam intactos; instaladores baixados na pasta Downloads ou na Área de Trabalho não são apagados.

## Build e publicação
O GitHub Actions restaura o pacote-fonte dividido em `source_bundle.part*.b64`, compila os dois executáveis para Windows x64 e publica:
- `NexoraDesktop.exe`
- `NexoraInstaller.exe`
- `SHA256SUMS.txt`

Para cada versão nova, atualizar `VERSION` e o pacote-fonte. O workflow publica automaticamente uma Release correspondente.

## Limitações
Algumas ferramentas de pacotes de ícones, modo gamer, wallpaper animado e centralização de ícones continuam em desenvolvimento e são apresentadas como indisponíveis na interface. O build passa em compilação cruzada para Windows x64; o funcionamento final deve ser conferido em uma máquina Windows real.
