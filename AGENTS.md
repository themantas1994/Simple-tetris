# Regras de trabalho para o Codex

## Antes de editar

- Responde em português europeu, salvo indicação em contrário. Mantém o idioma e as convenções do código, da documentação e da interface do projeto.
- Confirma o ramo de base e o estado local com `git status --short --branch`. Preserva o trabalho em curso. Consulta as instruções da pasta, o guia do projeto e a parte relevante da integração contínua (CI).
- Define o resultado observável e o comando que o comprova. Para um erro, começa por reproduzi-lo e deixa um teste de regressão sempre que possível.
- Localiza os pontos de entrada, os consumidores e os testes com pesquisas específicas. Usa o mapa do projeto quando existir. Evita ler árvores inteiras, binários, ficheiros gerados e registos extensos.

## Ao implementar

- Faz a alteração mais pequena que resolva o pedido completo. Inclui os testes, a migração de dados e a documentação que o comportamento exigir. Separa limpezas sem relação com o pedido.
- Reutiliza primeiro os padrões do projeto, a biblioteca padrão e as dependências instaladas. Para uma dependência nova, verifica a licença, o impacto no tamanho e o ficheiro de versões.
- Altera a fonte dos dados gerados e executa o gerador previsto. Preserva as referências congeladas, o formato dos dados guardados e a compatibilidade das interfaces.
- Mantém segredos, chaves de assinatura, dados pessoais e registos de sessões fora dos commits e dos relatórios.

## Ao verificar e entregar

- Durante a edição, começa pelo teste mais próximo da alteração. Antes da entrega, executa as verificações exigidas pelo projeto. Respeita as instruções específicas do diretório e confirma os comandos na versão atual do código.
- Para otimizar, define primeiro a métrica, a carga e o critério de aceitação. Compara a mesma entrada nas duas revisões, no mesmo ambiente. Confirma que o resultado funcional se mantém e comunica a variação entre repetições.
- Mantém o código de saída real de cada comando. Distingue sucesso, falha, teste omitido e verificação pendente. Mostra apenas o excerto útil de uma falha.
- Revê o diff, incluindo ficheiros novos. Se for pedido um ramo, usa `codex/<tema>` salvo convenção local. Deixa a integração para quem mantém o projeto, salvo instrução explícita e compatível com as regras do projeto.
- Conclui com o que mudou, os comandos executados e respetivos resultados, e o que ficou por validar.

## Simple-tetris · Python e Pygame

O programa arranca em `tetris.py`. A importação inicializa o Pygame e entra no ciclo principal. Para introduzir testes unitários, separa primeiro o arranque da lógica que pretendes testar sem abrir uma janela.

### Verificação

- Corre `python -m py_compile tetris.py` para detetar erros de sintaxe. Num ambiente com Pygame e ecrã, executa `python tetris.py`.
- Testa rotação junto de ambas as paredes, rotação bloqueada, remoção de linhas consecutivas, subida de nível e reinício com R após o fim da partida. Confirma que a peça apresentada na pré-visualização é a próxima a entrar.
- Se alterares o fim da partida, cria um caso em que a próxima peça anunciada e uma peça sorteada de novo teriam colisões diferentes. Verifica qual delas determina o fim.

### Otimização

O ciclo observado constrói `pygame.font.Font(None, 36)` a cada fotograma. Testa criar a fonte uma vez depois de iniciar o Pygame e voltar a renderizar a pontuação e o nível só quando mudarem. Compara o tempo de desenho antes da espera de `clock.tick(FPS)`, com a mesma sequência de peças. Confirma também o reinício. Há duas definições de `draw_next_tetromino` na revisão analisada. Se mexeres nessa função, conserva uma única implementação após verificar a pré-visualização.
