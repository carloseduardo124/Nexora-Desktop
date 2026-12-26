# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64, desenvolvido em Go e Win32.

## V0.6.0 — Nexora Dashboard

A tela inicial foi refeita para seguir a composição visual do conceito Nexora V1:
- Sidebar com marca Nexora e navegação para Início, Otimização, Personalização, Desempenho, Limpeza, Ferramentas, Modo Gamer, Atualizações, Configurações e Sobre.
- Banner de boas-vindas com assinatura visual violeta e indicador de versão.
- Quatro cartões circulares para CPU, RAM, GPU e armazenamento.
- Gráfico de histórico de CPU e RAM.
- Painel de status do sistema.
- Coluna de ações rápidas e ferramentas úteis.
- Seletor do perfil de energia com botão para aplicar.

## Dados e ações reais

- CPU coletada por GetSystemTimes em intervalo fixo; mouse e repintura da tela não iniciam nova amostragem.
- RAM obtida com GlobalMemoryStatusEx.
- Armazenamento da unidade do sistema obtido com GetDiskFreeSpaceExW.
- GPU fica indisponível quando não há uma fonte de telemetria confiável. O aplicativo não inventa percentuais.
- Perfis Equilibrado, Alto desempenho e Economia de energia usam powercfg; o plano anterior é salvo para restauração.
- Modo Gamer abre as configurações nativas do Windows.
- Backup exporta um snapshot JSON das configurações reconhecidas; a restauração aceita apenas as entradas conhecidas pelo Nexora.
- Limpeza e otimização rápida removem apenas arquivos regulares antigos diretamente na pasta temporária do usuário, após confirmação. Não percorrem Documentos, Downloads ou diretórios do Windows.
- Central de Atualizações consulta GitHub Releases, confere SHA-256 e preserva rollback durante a instalação.

## Testes e compilação

O workflow do GitHub executa go test ./metrics, go vet do aplicativo e do instalador, compila o aplicativo e o instalador para Windows x64 e publica SHA256SUMS.txt.

O código foi compilado e testado neste ambiente. Como a interface nativa ainda precisa ser executada no Windows para a validação visual final, confira a tela no computador após a atualização e reporte diferenças de layout ou comportamento.

## Recursos em desenvolvimento

A utilização de GPU depende da telemetria do driver. Pacotes de ícones, wallpaper animado e outras ferramentas que ainda não têm implementação completa permanecem identificados como em desenvolvimento.

## Atualizações

A Central de Atualizações consulta a última GitHub Release deste repositório, compara a versão instalada, baixa NexoraDesktop.exe, valida SHA-256 em SHA256SUMS.txt e só então oferece a instalação. O processo auxiliar mantém o executável anterior até confirmar que a nova versão iniciou corretamente.
