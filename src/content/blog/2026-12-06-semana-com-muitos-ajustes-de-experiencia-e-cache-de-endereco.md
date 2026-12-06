---
titulo: "Semana com muitos ajustes de experiência e cache de endereço"
data: 2026-12-06
resumo: "Semana de entregas e correções em três projetos: aplicativo de finanças, plataforma web de um parceiro e o PDV de lanchonetes."
tags: [frontend, backend, react, performance, integracoes]
projetos: ["Aplicativo de finanças", "Plataforma web de um parceiro", "Sistema de pedidos e PDV para lanchonetes"]
origem: bot-semanal
semana: 2026-W49
---

A semana girou em torno de polir o dia a dia de quem usa os três projetos ativos: textos que enganam, validações que faltavam e um pouco de performance de verdade na busca de endereço.

## Aplicativo de finanças: linguagem honesta e menos fricção

No aplicativo de finanças, o foco foi coerência de textos e validação. As mensagens de erro agora estão em pt-br, e removi textos e links que levavam a telas que não existiam. Também trabalhei nos erros com ação de "tentar de novo", no campo de valor obrigatório e nas confirmações do app no uso cotidiano.

Nos ajustes, corriji o cálculo do teto envolvendo centavos, deixei claro o aviso sobre o que o app realmente mostra e habilitei a edição de meta. Padronizei uma única régua para a pergunta "quanto devo" na tela inicial e ajustei selo, lembrete e a integração com o WhatsApp.

O que aprendi: mensagens de erro são parte da interface tanto quanto botões — quando o texto promete algo que o app não entrega, a confiança do usuário cai junto.

## Plataforma web de um parceiro: muitas correções e um ganho de performance

Na plataforma web do parceiro, o destaque foi o download de certificado: agora o resultado e o botão "Baixar certificado" aparecem tanto na lista quanto no detalhe do atleta. No fluxo de importação, a plataforma avisa quando o nome da planilha difere do da inscrição e o log passou a ser estruturado. O sistema de avisos passou a registrar entregue, lido e falha, e o custo do WhatsApp fica visível. Na troca pendente, surgiram as ações "Pagar diferença" e "Cancelar troca".

Em performance, chamei o ViaCEP e o BrasilAPI em paralelo, com cache. Foi o aprendizado mais direto da semana: serviços que fazem a mesma coisa podem ser combinados para reduzir latência, e cache evita repetir a mesma consulta.

Nas correções: voucher em português, link de Liberações apontando para Modalidades, o botão "Enviar ao cliente" agora explica o motivo do bloqueio e o X do hub foi ajustado. O desconto passou a considerar a última versão aprovada do orçamento e a interface explica o que falta. A numeração começa em 1 e peito com valor 0 manual é recusado. Cota paga fecha o diálogo, parceiro sem "Acesso negado", contagem em dias e horas, modo parcial/total explícito (total cancela a troca pendente) e o método de pagamento vem da inscrição. Por fim, o campo numérico permite apagar e redigir, e valores vazios ou abaixo do mínimo travam o botão Salvar.

O que aprendi: validação precisa considerar o estado de digitação, não só o valor final — travar Salvar com mínimo explícito é mais claro do que recusar depois do envio.

## Sistema de pedidos e PDV: organização das regras

No meu projeto pessoal de pedidos e PDV para lanchonetes, o trabalho foi de manutenção: atualizei a documentação apontando o arquivo de regras em `.claude/rules` e removi os caminhos mortos. Depois migrei as regras e a skill do `.claude` herdadas do Cursor e as versionei junto com o código.

O que aprendi: regras que ficam só no diretório da ferramenta tendem a envelhecer mal; versioná-las com o repositório mantém o contexto do projeto acessível para qualquer ambiente.

## Stack da semana

- TypeScript, React, Vite e Tailwind CSS no front
- Zod para validação no aplicativo de finanças
- Python, FastAPI, PostgreSQL e TanStack na plataforma do parceiro
- Express, Sequelize e Vitest no PDV
- ViaCEP e BrasilAPI na busca de endereço em paralelo com cache
- WhatsApp nos avisos e na integração do aplicativo de finanças
- Cursor nas regras e skills do projeto de PDV
