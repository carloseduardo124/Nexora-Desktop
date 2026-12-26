# Nexora Desktop

Aplicativo nativo para Windows 10/11 x64.

## V0.5.8 — Nexora Studio

- Interface redesenhada com tema claro profissional, alto contraste, cartões brancos, superfícies suaves e azul de destaque.
- Menu lateral alinhado com ícones vetoriais consistentes, rótulos legíveis e estado selecionado claro.
- Painéis de CPU e RAM com números em destaque, detalhes de uso e barras coloridas.
- Ícones de GPU, armazenamento, personalização, cursor, wallpapers e ferramentas redesenhados.
- Estados indisponíveis ficam visualmente distintos e não parecem ações ativas.
- Mensagens de ações aparecem em um aviso contextual; o rodapé deixa de repetir erros antigos em todas as páginas.
- Restaurar alterações agora diferencia “não há backup” de uma falha real, preservando o backup se a restauração falhar.
- Pintura com buffer de memória e apresentação via BitBlt; WM_ERASEBKGND é tratado sem apagar a janela antes do desenho.
- Hover invalida apenas o cartão anterior e o atual e usa WM_MOUSELEAVE para encerrar o destaque ao sair da janela.
- Leitura da CPU continua independente da repintura, em intervalo fixo de 2 segundos.

## Testes e build

O pipeline do GitHub executa os testes unitários de CPU, análise estática do aplicativo e do instalador, compilação Windows x64 e geração do manifesto SHA-256.

A ausência de cintilação é mitigada com dupla-bufferização e invalidação localizada; a validação visual final ainda deve ser feita em um Windows real.

## Atualizações

O aplicativo consulta a última GitHub Release deste repositório, compara a versão, baixa o executável, valida SHA-256 com SHA256SUMS.txt e só então oferece a instalação. O processo auxiliar mantém o executável anterior até confirmar que a nova versão continua ativa.
