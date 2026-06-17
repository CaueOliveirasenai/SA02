 Quais melhorias foram realizadas?
Ajuste de tela: O site foi configurado para não criar barras de rolagem horizontais em celulares.
Imagens organizadas: As imagens foram configuradas para não quebrar ou passar do tamanho da tela.
Efeito nos Cards: Adicionado um efeito visual que faz os blocos de notícias subirem de leve quando o mouse passa por cima.

  Quais elementos semânticos foram utilizados?
Foram usadas tags do HTML5 que ajudam os buscadores (como o Google) a entender a estrutura do site:
header: Para o topo do site.
nav: Para o menu de links.
section: Para a área da notícia de destaque.
main: Para a parte principal com todas as notícias.
footer: Para o rodapé com os contatos.

  Quais Media Queries foram implementadas?
Em vez de criar várias regras manuais de @media, o site usa o Flexbox e o CSS Grid de forma inteligente:
 O menu e o topo usam flex-wrap: wrap; , fazendo os elementos irem para baixo sozinhos em telas menores.
 O bloco de notícias usa grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));. Isso faz os cards se organizarem sozinhos em uma ou mais colunas dependendo do tamanho da tela (celular, tablet ou PC).

  Quais decisões de UX e UI foram adotadas?
 UI (Design): Uso da cor vermelha para dar destaque e identidade de portal de notícias urgentes.
 UX (Experiência): O topo do site fica fixo  (position: sticky) ao rolar a página, facilitando o acesso ao menu a qualquer momento.
Leitura: Fundo escuro atrás do texto da notícia principal para garantir que qualquer pessoa consiga ler o título sem esforço.
