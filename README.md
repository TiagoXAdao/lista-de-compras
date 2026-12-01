Minha Lista de Compras
Aplicação web simples para organizar uma lista de compras. Permite adicionar, editar, marcar como comprado, remover itens e compartilhar a lista por um link.
Funcionalidades
- Adicionar itens com nome, quantidade e setor.
- Editar itens já cadastrados.
- Marcar como comprado ou voltar o item para “A comprar”.
- Acompanhar o progresso por meio de um resumo e de uma barra visual.
- Organizar por estado: itens pendentes aparecem separados dos comprados.
- Copiar os itens pendentes para a área de transferência.
- Remover itens comprados, com confirmação por um segundo toque.
- Desmarcar todos os itens, após confirmação.
- Compartilhar a lista copiando um link que permite acessar e alterar a mesma lista.
- Interface responsiva, com tema claro/escuro conforme a preferência do sistema e animação ilustrativa do carrinho.
Tecnologias utilizadas
- HTML5
- CSS3
- JavaScript (sem framework)
- Supabase — banco de dados e sincronização da lista
- Supabase JavaScript Client v2, carregado por CDN
- Google Fonts: Inter e Bricolage Grotesque
Como a aplicação funciona
Ao iniciar, a aplicação cria ou recupera um código de lista de 32 caracteres hexadecimais. Esse código é colocado no fragmento da URL (#codigo) e enviado ao Supabase no cabeçalho HTTP x-lista.

Assim, quem abrir o mesmo link utiliza o mesmo código e acessa os mesmos itens. O código funciona como uma chave de acesso compartilhável: qualquer pessoa que tiver o link poderá visualizar e modificar aquela lista. Portanto, compartilhe-o somente com quem deve ter acesso.

As alterações são enviadas ao Supabase. O código também mantém uma fila de gravações para ordenar as atualizações feitas na mesma sessão e envia somente os registros alterados ou removidos. Ao voltar o foco para a janela, a aplicação consulta novamente os dados para atualizar a lista.
Configuração do Supabase
O arquivo index.html já contém a URL do projeto e uma chave pública (publishable). Para utilizar outro projeto, altere as constantes SUPABASE_URL e SUPABASE_KEY no início do script principal:
const SUPABASE_URL = "https://SEU-PROJETO.supabase.co";
const SUPABASE_KEY = "SUA_CHAVE_PUBLICA";
Use somente uma chave pública (publishable ou anon) no navegador. Nunca coloque uma chave service_role ou outro segredo administrativo no HTML/JavaScript do cliente.
Estrutura esperada da tabela
O código acessa uma tabela chamada itens, com os seguintes campos:
Campo	Finalidade
id	Identificador do item
nome	Nome do produto
quantidade	Quantidade informada
setor	Categoria/setor do produto
comprado	Indica se o item foi comprado (boolean)
posicao	Ordem do item na lista
criado_em	Data de criação; usada como critério secundário de ordenação


O código espera que id seja compatível com UUID, que comprado seja booleano e que posicao seja numérico. criado_em é utilizado na ordenação da consulta.

Exemplo de SQL para criar a tabela (confira e adapte à configuração de segurança do seu projeto):
create table public.itens (
  id uuid primary key,
  nome text not null,
  quantidade text,
  setor text,
  comprado boolean not null default false,
  posicao integer not null,
  criado_em timestamptz not null default now()
);
Segurança e acesso por lista
A aplicação envia o código da lista no cabeçalho x-lista, mas o index.html não configura as políticas de Row Level Security (RLS). Antes de publicar:
1. Ative e configure RLS na tabela public.itens.
2. Crie políticas de leitura, inserção, atualização e exclusão que validem o código recebido no cabeçalho x-lista.
3. Garanta que cada operação só possa acessar registros associados ao código de lista correspondente.
4. Teste o isolamento entre duas listas diferentes e confirme que uma lista não consegue ler, alterar ou excluir os itens de outra.
A política exata depende de como você decidir armazenar e validar o código da lista (por exemplo, por meio de uma coluna própria e de uma função/política no PostgreSQL). Essa estrutura de autorização não está definida no arquivo fornecido; não considere a simples presença do cabeçalho como proteção automática.
Importante: o código da lista aparece no link. Trate o link como uma senha: não o publique em locais abertos.

Executar localmente
Como o projeto é composto por um arquivo HTML, você pode:
1. Salvar ou clonar o projeto.
2. Conferir a URL e a chave pública do Supabase no index.html.
3. Configurar a tabela e as políticas de segurança no Supabase.
4. Abrir index.html em um navegador ou servi-lo por um servidor HTTP local.
Para publicar, envie o index.html para um serviço de hospedagem de sites estáticos (por exemplo, GitHub Pages, Netlify ou Vercel) e mantenha a configuração do Supabase correspondente ao ambiente.
Setores disponíveis
A aplicação oferece estes setores para classificar os produtos:
- Mercearia
- Hortifrúti
- Carnes
- Frios e laticínios
- Padaria
- Bebidas
- Limpeza
- Higiene
- Bebê
- Outros
Limitações observadas no código
- Não há autenticação de usuário: o acesso compartilhado é baseado no código presente no link.
- Não há tratamento de permissões ou configuração de RLS no próprio HTML.
- A aplicação depende de conexão com a internet para carregar o Supabase e sincronizar os dados.
- O arquivo contém uma alternativa de armazenamento local/integração com o ambiente Claude, mas, com SUPABASE_URL e SUPABASE_KEY preenchidas, o fluxo de inicialização tenta usar o Supabase primeiro.
- O código não inclui testes automatizados nem instruções de migração do banco.
Estrutura do projeto
.
└── index.html   # Interface, estilos, lógica da lista e integração com Supabase
