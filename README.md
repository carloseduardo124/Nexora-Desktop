# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64, desenvolvido em Go e Win32.

## V0.6.1 — Correção do Dashboard

A versão corrige o layout exibido na V0.6.0:
- As quatro métricas de hardware agora ocupam uma única linha, com largura igual e títulos delimitados.
- O gráfico e o status ficam em uma segunda linha, sem ações invadindo os cartões.
- Ações rápidas e ferramentas ficam em painéis independentes, lado a lado, cada um com botões em grade 2×2.
- O perfil de otimização fica em uma faixa própria na parte inferior.
- O traço decorativo do banner permanece à direita e não atravessa título ou subtítulo.
- Textos longos são truncados dentro da área dos controles, em vez de atravessar outros painéis.
- Cartões e controles são calculados a partir da largura disponível, incluindo uma configuração mais compacta em janelas baixas.

## Recursos

- CPU coletada por GetSystemTimes em intervalo fixo; movimento do mouse e repintura não iniciam nova amostragem.
- RAM obtida com GlobalMemoryStatusEx.
- Armazenamento da unidade do sistema obtido com GetDiskFreeSpaceExW.
- GPU é exibida como indisponível quando o driver não fornece telemetria confiável.
- Perfis de energia usam powercfg e guardam o plano anterior para restauração.
- Modo Gamer abre configurações nativas do Windows.
- Backups exportam configurações reconhecidas pelo Nexora.
- Limpeza remove apenas arquivos antigos reconhecidos na pasta temporária do usuário, após confirmação.
- Atualizador consulta GitHub Releases, verifica SHA-256 e mantém rollback.

## Pipeline

O GitHub Actions remonta a base V0.6.0 e aplica os patches V0.6.1 versionados em patches/. Executa go test ./metrics, go vet . e go vet ./installer, compila o aplicativo e instalador para Windows x64 e publica SHA256SUMS.txt.

A compilação e os testes automatizados passaram. A confirmação visual final do layout ainda precisa ser feita em um Windows real, na resolução usada pelo cliente.
