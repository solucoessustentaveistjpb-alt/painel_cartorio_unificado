# Painel Cartório Unificado TJPB

Ferramenta estática de página única para o Cartório Unificado Cível de Conhecimento do Tribunal de Justiça da Paraíba. O painel abre no navegador e reúne atalhos de trabalho, consulta de processos pelo subdígito, modelos de prompts jurídicos e o guia interno de distribuição.

## Acesso publicado

O painel está disponível no GitHub Pages:

https://solucoessustentaveistjpb-alt.github.io/painel_cartorio_unificado/

A entrada exige usuário e senha na tela inicial. Depois do acesso, use o menu para navegar entre as áreas e o botão **Sair** para encerrar a sessão.

## Principais funcionalidades e como usar

### Balcão e Serviços

Atalhos para o expediente, abertos em nova aba:

- registro de ponto remoto, com data e hora atuais;
- Admin Balcão, Balcão Virtual TJPB e Portal do Usuário;
- sistemas institucionais: ADM-RH, consignados, lista de ramais, custas judiciais, DJE e SEI;
- Google Workspace: Chat, Docs, Drive, Gmail e Meet;
- pesquisa e IA: Google Gemini, Jusbrasil, Jus IA e Minuta IA TJPB.

### Consulta de Processos

**Busca individual:** informe o número CNJ com ou sem pontuação (20 dígitos) e clique em **Consultar**. O painel mostra o subdígito, a equipe vinculada e o servidor responsável, com opção de copiar o número.

**Busca em lote:** cole a lista de processos ou importe um arquivo `.txt` ou `.csv` e clique em **Processar Lote**. A tabela apresenta processo, subdígito, servidor e equipe. É possível baixar o resultado em HTML ou em planilha Excel.

O subdígito corresponde aos dois algarismos nas posições 6 e 7 do número serial do processo, imediatamente antes do hífen no padrão CNJ.

### Relatórios gerenciais

Na área de consulta:

- **Relatório do Dia (Histórico Completo):** exporta as consultas individuais e em lote feitas na sessão atual;
- **Relatório da Memória de Lote (.xls):** exporta os processos carregados no lote.

### Prompts Jurídicos IA

Quatro modelos prontos para copiar e usar no Gemini, ChatGPT ou Minuta IA: certidão de decurso de prazo, síntese de petição inicial, ato ordinatório de especificação de provas e minuta de ofício requisitório.

### Manual e Suporte

Guia com a regra do subdígito, a divisão de equipes, as chefias das varas cíveis e os canais da coordenação.

O painel também oferece modo claro/escuro e um lembrete periódico de pausa para hidratação.

## Dados, backup e importação

O código **não** usa `localStorage` nem `IndexedDB`. Consultas, histórico do dia e memória de lote ficam apenas na memória da sessão do navegador. Recarregar a página, fechar a aba ou sair do painel apaga esses dados.

Para guardar o trabalho:

1. exporte o relatório do dia ou a planilha/HTML do lote antes de limpar a memória ou encerrar a sessão;
2. na busca em lote, importe novamente um arquivo `.txt` ou `.csv` com os números de processo, se precisar reprocessar a lista.

**Limpar Caixa** apaga só o texto de entrada. **Excluir Memória** remove a lista processada da sessão; o próprio painel sugere baixar o relatório antes dessa ação.

## Estrutura de arquivos e atualização

| Arquivo | Função |
| --- | --- |
| `index.html` | Aplicação completa (interface e lógica) |
| `README.md` | Documentação do repositório |
| `.nojekyll` | Evita o processamento Jekyll no GitHub Pages |
| `.github/workflows/static.yml` | Publica o conteúdo estático no GitHub Pages |

Não há etapa de build. Para atualizar o painel publicado, altere os arquivos necessários e mescle as mudanças na branch `main`. O workflow de GitHub Pages dispara nesse push e republica o site.
