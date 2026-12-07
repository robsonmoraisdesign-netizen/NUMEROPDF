# NUMEROPDF

Aplicação desktop em Rust para organizar PDFs e numerar pranchas. Interface nativa egui; operações PDF e renderização por módulos do [PDFCraft](https://github.com/storytold/pdfcraft), fixados em um submódulo. Sem JavaScript, Electron, Tauri ou serviços remotos de processamento.

**Estado: alpha 0.4.0.** O núcleo foi compilado e testado em Linux; a interface foi compilada, mas ainda requer validação interativa em Windows. Não é uma versão final.

## Implementado

- Abrir vários PDFs por seleção ou arrastar e soltar. Página centralizada e ajustada à tela na abertura.
- Zoom de 10% a 800%, pelo controle ou Ctrl + rolagem, sem bloquear navegação durante processamento.
- Renderizador persistente em segundo plano, cache de imagens de 64 MiB e atraso de 150 ms para agrupar mudanças de zoom. A imagem anterior continua visível durante o refinamento.
- Numerar PDFs em lote, com sequência reiniciada por documento, progresso e relatório de falhas. Arquivos existentes nunca são sobrescritos.
- Mesclar arquivos, extrair intervalos e dividir em um arquivo por página.
- Extrair/reordenar listas de páginas pelo CLI.
- Exportar a página visível em PNG com DPI configurável.
- Reconhecer blocos de texto completos `01/06`, detectar tamanho da fonte e limites da célula fechada (ou os limites do próprio texto), e substituí-los sem cobertura branca. A edição remove o bloco original pelo PDFCraft.
- Numerar um intervalo, escolher número inicial e quantidade de dígitos; incluir/excluir o total, prefixo e separador. Total pode ser quantidade de folhas ou último número.
- Escolher Helvetica, Times ou Courier; tamanho, negrito, itálico e cor. Ajuste de tamanho à área disponível.
- Criar contagem em área manual, desenhada na prévia ou informada em pontos PDF.
- Detectar candidatos a quadrados com X ou +, pelo raster, com cor e tolerância configuráveis. Quadrados preenchidos são rejeitados. O botão **Salvar marcador SVG** cria um símbolo escalável na cor e forma selecionadas.
- Gerar prévia a partir dos mesmos bytes PDF que serão exportados; alternar antes/depois. Alterar configurações invalida a prévia anterior.
- Salvar e carregar padrões JSON; desfazer a última operação de organização.
- Salvar cópias atomicamente sem sobrescrever arquivos existentes.

## Uso

1. Abra ou arraste um PDF. O painel mostra o intervalo sugerido e um exemplo da primeira folha.
2. Clique em **Gerar números** para imprimir `1`, `2`, `3`… Marque **Com total** ao lado do botão para imprimir `1/12`, `2/12`… em um intervalo de 12 folhas.
3. Confira a prévia e clique em **Salvar PDF numerado…**. A comparação com o original só muda a visualização.
4. Abra **Opções avançadas** pela seta para ajustar intervalo, início, estilo, marcador ou área manual. **Ferramentas** reúne as operações de organização e exportação PNG. Com vários arquivos, abra **Lote** para gerar e exportar todos.

A interface inicia no modo automático. Quando encontra contagens editáveis, sugere o intervalo entre a primeira e a última folha identificadas. Sem contagens, seleciona o documento inteiro. Em cada folha do intervalo, substitui a contagem reconhecida ou procura espaço no rodapé, evitando texto editável. Verifique a prévia em pranchas com carimbos gráficos ou imagens. Se houver contagens em posições distintas, o programa indica a página para seleção manual. O modo avançado **Substituir contagem existente** exige uma contagem em todas as folhas escolhidas. Os padrões JSON existentes mantêm suas opções.

O reconhecimento inclui `01/06`, `Folha 1 / 6` e `Página 1 de 6`. Também reconhece números isolados na extremidade direita da linha de carimbos que traz **AMBIENTE:** e **VISTA:** no rodapé, inclusive quando o mesmo valor se repete em várias pranchas. Para outro modelo de carimbo, abra **Opções avançadas → Substituir contagem existente → Selecionar região da contagem** e desenhe a região em volta do número. A seleção aceita números isolados e informa a página quando há mais de uma posição possível. Ao reabrir uma cópia gerada por esta versão, o programa também reconhece os números sem total que gravou. O estudo de interface e os critérios de validação estão em [Design da numeração](docs/DESIGN-DA-NUMERACAO.md).

O modo de marcador requer habilitar explicitamente **cobertura branca**. Nesta versão, o marcador continua no PDF sob a cobertura: não é remoção definitiva nem redaction. Usar apenas em fundo branco. A detecção é raster, experimental, e deve ser revisada antes da exportação. O símbolo editável está em `assets/marcador-roxo.svg` (10 mm, roxo #961EC8); mantenha tamanho suficiente para a contagem.

## Compilar

```sh
git clone --recurse-submodules https://github.com/robsonmoraisdesign-netizen/NUMEROPDF.git
cd NUMEROPDF
rustup update stable
cargo run --release
```

Rust 1.95 ou superior e ferramentas de compilação nativas. No Windows, instalar Rust com toolchain MSVC e Visual Studio Build Tools (C++). O workflow de GitHub Actions gera um pacote portátil Windows x64 após os testes; conferir o resultado em **Actions**, sem presumir aprovação da compilação.

```sh
cargo fmt --check
cargo clippy --all-targets --no-deps -- -D warnings
cargo test --locked
```

## Linha de comando

Sem argumentos, abre a interface. Todos os caminhos de saída precisam ser novos.

```sh
numeropdf inspect entrada.pdf
numeropdf number entrada.pdf numerado.pdf examples/numeracao.json
numeropdf extract entrada.pdf selecionado.pdf 3,1,2
numeropdf merge unido.pdf primeiro.pdf segundo.pdf
numeropdf split entrada.pdf nova-pasta
numeropdf render entrada.pdf pagina.png 2 150
```

No JSON, `first_page` e `last_page` são índices inclusivos começando em **zero**. Na interface e no CLI `render`/`extract`, páginas começam em **um**. `start` é o número impresso, independente da página inicial. Não inserir documentos particulares no repositório público.

## Limitações e próximas etapas

- Sem OCR de contagem em PDFs escaneados; números precisam ser texto editável para substituição automática.
- Seleção entre vários candidatos e múltiplos intervalos com capas intermediárias ainda não estão na interface.
- Marcador detectado por imagem, sem remoção vetorial definitiva. Cores configuráveis e símbolos X/+; símbolos arbitrários ainda não suportados.
- Não há importação de fontes TTF/OTF, miniaturas, exportação de imagens em lote ou histórico completo.
- Zoom renderiza a folha inteira; visualização por blocos para zoom extremo ainda não implementada. Rasters acima dos limites do PDFCraft são recusados.
- PDFs protegidos por senha são recusados. Edições em documentos assinados invalidam assinaturas; usar cópias adequadas.
- Divisão pode deixar páginas já exportadas se ocorrer erro de disco; o erro informa a quantidade concluída.
- Não foi feita validação interativa do executável Windows.

Arquitetura e evidências: [docs/VALIDACAO.md](docs/VALIDACAO.md). Licenças do PDFCraft e dependências são preservadas no submódulo; a aplicação não utiliza marcas visuais ArtCraft.

## Uso das melhorias da versão 0.2

Abra ou solte vários PDFs sobre a janela. Todos são lidos e analisados automaticamente em segundo plano. No painel **Lote**, aguarde a leitura, ajuste a numeração e use **Gerar numeração de todos**. Confira as prévias nas abas, use **Escolher pasta de exportação…** e depois **Exportar todos os PDFs**. O limite da lista é de 1.000 arquivos.

Segure **Ctrl** e gire a roda sobre a página para aproximar ou afastar. A página fica centralizada quando cabe na área disponível; com zoom maior, as barras permitem examinar toda a folha. Ao mudar zoom, a visualização volta ao centro.

Em **Substituir contagem existente**, o tamanho original é detectado por padrão e ajustado para caber. Desmarque **Detectar tamanho da fonte existente** para usar o tamanho manual. A detecção automática desta versão reconhece texto editável no formato `01/06`; não inclui OCR de contagens em imagens. Candidatos ausentes ou ambíguos geram erro para revisão.

## Versão 0.3 — substituição verificada e abas

- Cada arquivo aberto aparece em uma aba com **×**. Trocar de aba mantém página, zoom, configuração e prévia daquele documento. Fechar a última aba mantém o aplicativo aberto. Há aviso antes de descartar alterações não salvas; troca e fechamento aguardam a operação em andamento terminar.
- Os documentos são analisados automaticamente na importação. Ao sair de uma aba, o cache de renderização e o trabalhador são liberados para limitar o consumo de memória e threads.
- A detecção usa linhas de texto editáveis, incluindo contagens agrupadas com outros textos em um parágrafo e espaços em `01 / 12`. Datas não são consideradas contagem.
- Ao abrir, o programa sugere o intervalo entre a primeira e a última folha com contagem, preservando capas sem número. Revise o intervalo: uma folha sem contagem no meio continua gerando erro, sem substituição parcial.
- **Substituir contagem existente** remove as linhas antigas, relê a região e só então insere o novo texto. Contagens previamente sobrepostas na mesma posição também são removidas. Regiões distintas continuam exigindo escolha do usuário.
- **Selecionar região da contagem** restringe a busca sem mudar para o modo de nova numeração. O modo manual recusa adicionar um número sobre uma contagem detectada e orienta usar substituição.
- OCR de imagens, texto convertido em curvas e edição de texto dentro de Form XObjects não estão implementados. A verificação cobre os textos editáveis reconhecidos; a prévia deve ser conferida antes de salvar.

## Versão 0.4 — leitura automática e exportação em lote

1. Adicione todos os PDFs pelo seletor ou arraste-os para a janela. O aplicativo lê cada arquivo e detecta seu intervalo de numeração sem precisar selecionar cada aba. Um arquivo inválido é indicado com erro; a leitura continua nos demais.
2. Ajuste o estilo e o número inicial na aba atual. Por padrão, **Gerar numeração de todos** aplica essas configurações aos documentos válidos, preservando o intervalo de cada um. Desmarque a opção de estilo compartilhado para usar a configuração individual de cada aba. A sequência reinicia em cada documento.
3. Confira as prévias nas abas. A geração usa o PDF original carregado, sem acumular novas contagens sobre uma prévia anterior.
4. Escolha a pasta de exportação e clique em **Exportar todos os PDFs**. Cada documento vira um arquivo separado, com o **nome original completo**, sem prefixos nem sufixos. Por exemplo, `SUITE MASTER.pdf` continua `SUITE MASTER.pdf`.

A exportação usa a prévia numerada, mesmo quando a opção antes/depois está mostrando o original. Se ainda não houve numeração, exporta o documento carregado. Arquivos com erro na última geração são informados e não são exportados silenciosamente como originais.

Arquivos de pastas diferentes com nomes iguais (ignorando maiúsculas/minúsculas) são reportados para exportação em destinos separados. Arquivos já existentes nunca são sobrescritos, inclusive os originais. Escolha uma pasta de saída vazia para exportar novamente com os mesmos nomes. O botão de salvar um único PDF também sugere o nome original.

A leitura é sequencial em segundo plano; os PDFs carregados e as prévias ficam em memória para revisão. Lotes muito grandes podem consumir memória significativa. A pasta escolhida é mantida durante a sessão.
