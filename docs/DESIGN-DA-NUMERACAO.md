# Design da numeração

## Tarefas e diagnóstico

Quem abre uma prancha para numerá-la precisa tomar duas decisões imediatas. A primeira é qual documento usar. A segunda é se cada folha deve mostrar apenas a posição ou também o total. Intervalo, tipo de letra, coordenadas e tolerância de cor exigem conhecimento diferente. Na interface anterior, a seção de lote aparecia aberta até com um único PDF e o comando de gerar prévia ficava depois de todos esses controles.

A revisão considerou três tarefas concretas.

| Tarefa | Informação necessária antes de gerar | Resultado esperado |
| --- | --- | --- |
| Numerar um PDF recebido | Aba ativa, folhas incluídas, exemplo com ou sem total | Cópia numerada pronta para conferir e salvar |
| Atualizar o carimbo de uma prancha | Contagem reconhecida, intervalo e região em caso de ambiguidade | Substituição no lugar da contagem antiga |
| Numerar uma entrega com vários PDFs | Arquivos lidos, intervalos individuais, estilo compartilhado e destino | Um arquivo por documento e falhas identificáveis |

## Hierarquia e descoberta

A divulgação progressiva funciona quando o primeiro nível basta para concluir a tarefa comum e o segundo nível tem um ponto de acesso reconhecível. Por isso, o painel mantém **Gerar números**, **Com total** e a amostra de saída juntos. O comando atua na aba visível. A ação para todos os documentos traz “todos” no próprio nome e fica na seção de lote. O usuário pode conferir o alcance da operação antes de iniciá-la. [Nielsen Norman Group, Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)

A seta abre uma seção no próprio painel e mantém a prancha visível. A linha inteira tem o rótulo **Opções avançadas**, o que dá significado à seta e amplia a área de acionamento. O conteúdo tem ordem de trabalho: sequência, posição e texto. As opções específicas de marcador e área manual aparecem quando esse modo é escolhido. O padrão de expansão da Microsoft é particularmente relevante para este aplicativo desktop; o padrão de disclosure do W3C fornece critérios adicionais para avaliar interação por teclado e comunicação do estado expandido. [Microsoft, Expander](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/expander) · [W3C, Disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)

## Controles e legibilidade

**Gerar números** descreve o resultado da ação. Recebe a maior área de clique e o destaque de cor do painel. A gravação aparece quando a cópia numerada está pronta. Mesclar, dividir e exportar imagem passam para o menu Ferramentas. Essa hierarquia reduz a competição entre comandos e evita que um clique para experimentar uma configuração abra imediatamente um diálogo de arquivo. [GNOME, Buttons](https://developer.gnome.org/hig/patterns/controls/buttons.html) · [GOV.UK, Button](https://design-system.service.gov.uk/components/button/)

**Com total** expressa uma escolha binária independente. A caixa começa desmarcada. Um exemplo numérico mostra a consequência da escolha, inclusive quando a primeira folha do intervalo difere do primeiro número impresso. Para um intervalo de 12 folhas com início em 5, a amostra pode ser 5/12; o modo avançado também permite usar o último número da sequência como denominador. [GOV.UK, Checkboxes](https://design-system.service.gov.uk/components/checkboxes/)

O botão principal tem altura mínima de 38 pontos lógicos. Os controles do painel usam altura de interação de 28 pontos e a linha pode quebrar se faltar largura. A caixa, o texto e a seta continuam identificáveis sem depender apenas da cor. As referências de foco visível, tamanho de alvo e contraste servem como critérios de inspeção para o aplicativo nativo. A avaliação com leitor de tela e diferentes escalas de exibição permanece pendente. [W3C, Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · [GOV.UK, Focus states](https://design-system.service.gov.uk/get-started/focus-states/)

## Confiança na automação

| Situação | Comportamento da interface e do motor |
| --- | --- |
| Nenhuma contagem reconhecida no documento | Sugere todas as folhas. Procura espaço no centro do rodapé, depois à direita e à esquerda. |
| Capas e folhas numeradas | Mostra o intervalo entre a primeira e a última contagem encontradas. O usuário pode incluir capas pelas opções avançadas. |
| Folha sem contagem entre duas numeradas | No modo automático, cria o número no rodapé e mantém a sequência. |
| Duas contagens em regiões distintas | Informa a página e orienta restringir a busca antes de substituir. |
| Texto editável nas três posições do rodapé | Indica a folha e orienta escolher uma área manual. |
| Usuário muda o total depois de gerar | A prévia perde a validade. Uma nova geração calcula os números a partir do documento carregado. |
| Usuário compara o original antes de salvar | O botão de salvar usa os bytes do resultado numerado. |

A mensagem de falha precisa responder a três perguntas: qual página exige atenção, o que o programa encontrou e qual controle permite prosseguir. O processamento em segundo plano informa atividade e a cópia aparece para conferência. A garantia sobre rodapés se limita ao texto editável. Uma imagem digitalizada ou um desenho pode ocupar visualmente a região. [Nielsen Norman Group, Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/) · [W3C, Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)

## Avaliação de uso

O estudo combina revisão das referências e inspeção do fluxo implementado. Os testes automatizados verificam documentos, estado da interface e exportação. Uma sessão com usuários ainda precisa medir se a nova hierarquia melhora a execução das tarefas no Windows.

| Tarefa para a sessão | Evidência a observar |
| --- | --- |
| Abrir um PDF de quatro páginas e numerá-lo | A pessoa chega à cópia salva sem expandir opções? |
| Repetir com total e conferir a última folha | O exemplo permite antecipar 4/4? A cópia salva confere com a prévia? |
| Preservar a capa e iniciar a sequência em 10 | A pessoa encontra o intervalo e distingue folha física de número impresso? |
| Corrigir um carimbo com duas contagens | A mensagem conduz à folha e ao seletor de região? |
| Numerar dois PDFs com tamanhos diferentes | A pessoa distingue gerar para a aba atual de gerar para o lote? |
| Executar a tarefa com teclado e escala de 150% | O foco fica visível, os nomes são legíveis e a área de salvar fica alcançável? |

Registrar conclusão sem ajuda, cliques no comando errado e necessidade de refazer a exportação. Separar observações sobre a interface de falhas de reconhecimento do PDF.
