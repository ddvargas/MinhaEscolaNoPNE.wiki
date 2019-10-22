# Plano de Testes
Este é um plano de testes para a ferramenta **Minha Escola no PNE**. Ele está estruturado em pequenas tarefas, que podem ser realizadas na ordem que você preferir. Incentivamos também o usuário explorar livremente a ferramenta. Após a exploração e execução das tarefas de teste, pedimos que preencha o formulário, que está no final desta página, para termos retorno e aprimorar a ferramenta.

Você pode acessar a ferramenta aqui: [projetominhaescolanopne.danielvargas-dv.com.br/](http://projetominhaescolanopne.danielvargas-dv.com.br/)




## Usos e Navegação

### Tarefa 1
Essa tarefa testa a navegação e o uso da ferramenta.

**O que observar:** Observe se os itens de navegação permanecem os mesmos, com o comportamento esperado, se as páginas solicitadas estão carregando, se é possível usar os botões e demais recursos do seu navegador web, outros comportamentos esperados ou inesperados.

**Siga os passos abaixo:**
1. A partir da página inicial, selecione o estado "Acre";
2. Na caixa de busca, digite "amiguinhos";
3. Selecione a instituição "Esc Creche Amiguinhos de Jesus";
4. Clique em pesquisar para carregar os resultados;
5. Navegue entre as demais páginas usando os itens do menú e depois os recursos de "voltar" e "prosseguir" do seu navegador.




## Página inicial

### Tarefa 2
Essa tarefa testa a página inicial da ferramenta.

**O que observar:** Observe se consegue encontrar a instituição trocando os estado selecionados e o item "selecione um estado", se os resultados da instituição correta são carregados, se ao trocar de estados não aparece a mesma instituição nas sugestões. Outros comportamentos esperados ou inesperados.

**Siga os passos abaixo:**
1. Selecione o estado "Rio de Janeiro";
2. Procure pela instituição "Centro Educacional Recriar";
3. Selecione a instituição do passo anterior do município "Itaboraí";
4. Selecione outro estado;
5. Procure por outra instituição qualquer;
6. Selecione a instituição desejada;
7. Clique no botão para carregar a página de resultados.


### Tarefa 3
Essa tarefa testa a falta de conexão com a internet da página inicial da ferramenta.

**O que observar:** Se consegue identificar, pela ferramenta, quando há um erro de conexão. Outros comportamentos esperados ou inesperados.

**Siga os passos abaixo:**
1. Carregar a página inicial;
2. Desconectar-se da internet;
3. Selecionar um estado.
4. Digitar um termo de busca no caixa de busca.



## Página de resultados

### Tarefa 4
Essa tarefa testa erros na recuperação de informações da instituição e erros na recuperação dos dados das metas.

**O que observar:** Observe se todas as informações da instituição são mostradas, e se são mostrados os gráficos das metas de maneira correta e se há alguma mensagem de erro ou explicando que a instituição não se enquadra na meta. Outros comportamentos esperados ou inesperados.

**Siga os passos abaixo:**
1. Selecione o estado "Santa Catarina";
2. Digite o termo de busca "tonon" no campo de busca;
3. Selecione a instituição "Cei Maria Mendonca Tonon" do município "Capivari de Baixo";
4. Clique no botão "Pesquisar" para carregar a página de resultados;
5. Navegue entre as metas.

### Tarefa 5
Essa tarefa testa erro de conexão da página de resultados.

**O que observar:** Observe se ao carregar ou durante o carregamento da página é apresentado alguma mensagem de erro de conexão. Outros comportamentos esperados ou inesperados.

**Siga os passo abaixo:**
1. Selecione o estado "Rio Grande do Sul";
2. Digite o termo de busca "avelino" no campo de busca;
3. Selecione a instituição "Eeem Antonio Avelino Boff" do município "Caxias do Sul";
4. Clique no botão "Pesquisar" para carregar a página de resultados;
5. Desconecte-se da internet.



# Fim dos testes
Pronto! Agora que terminou os testes, você pode acessar o formulário aqui para dar o _feedback_