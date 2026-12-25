# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64, construído em Go e Win32.

## V0.5.5
- Redesenho da interface geral: navegação lateral consistente, cabeçalhos por seção, cartões padronizados e melhor hierarquia visual.
- Ícones de navegação e ações separados dos textos.
- Central de atualizações sem glifos de sincronização duplicados: ícone estático de download, status legível e botão principal centralizado.
- Consulta de versão com comparação numérica para não oferecer downgrade.
- Download do executável com verificação SHA-256 antes de permitir instalação.
- Substituição com cópia de retorno e tentativa de reinício automático.

## Repositório e publicação
O código-fonte usado pelo workflow é guardado nas partes `source_bundle.part*.b64`. O workflow restaura o ZIP, compila os binários em um runner Windows x64 e publica a Release a partir do arquivo `VERSION`.

Arquivos de cada Release:
- `NexoraDesktop.exe`
- `NexoraInstaller.exe`
- `SHA256SUMS.txt`

## Atualização no aplicativo
O Nexora consulta:
`https://api.github.com/repos/carloseduardo124/Nexora-Desktop/releases/latest`

O botão **Verificar atualizações** procura a versão mais recente. Se houver uma versão superior, o aplicativo baixa o executável, verifica SHA-256 e passa a oferecer **Instalar atualização**. O processo auxiliar aguarda o fechamento do Nexora, substitui o arquivo e tenta iniciar a nova versão; se a troca ou inicialização falhar, tenta restaurar a cópia anterior.

## Migração inicial
Instalações V0.5.2 e V0.5.4 devem ser migradas para V0.5.5. A V0.5.4 já consegue baixar e instalar esta atualização pela central; versões anteriores precisam usar o instalador uma vez.

## Limitações
Algumas ferramentas nas páginas Aparência, Ícones, Wallpapers, Otimização e Modo gamer continuam marcadas como em desenvolvimento. A interface foi compilada para Windows x64, mas deve ser validada no computador-alvo antes de distribuição ampla.
