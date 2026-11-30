# TaskFlow

Protótipo acadêmico de gestão de demandas e prazos administrativos.

**Autora:** Michele Machado Carvalho  
**Curso:** ADS T2 2025/4 — Faculdades Pequeno Príncipe

## Problema e proposta
Informações dispersas em e-mails, planilhas e anotações dificultam o acompanhamento de pendências. O TaskFlow reúne atividades, responsáveis, prazos, prioridades e andamento em um painel para equipes administrativas.

## Funcionalidades
- Cadastro e edição de demandas com título, descrição, responsável e prazo.
- Prioridades, status e percentual de conclusão sincronizados.
- Busca por título ou responsável e filtro por status.
- Indicadores e avisos internos de prazos vencidos, de hoje e dos próximos dois dias.

## Tecnologias
HTML, CSS e JavaScript, executados no navegador. Não há dependências externas de execução.

## Como executar
Baixe ou clone o repositório, mantenha os quatro arquivos principais na mesma pasta e abra `index.html` em um navegador moderno. Não há etapa de instalação ou compilação.

## Fluxo de demonstração
Cadastre uma demanda pendente; edite o progresso para 50%; marque como concluída; confira a lista, o resumo, a busca e o filtro.

## Limitações
Os dados ficam na memória da página e retornam aos exemplos iniciais ao recarregar. Não há banco de dados, contas individuais, compartilhamento de dados entre usuários ou avisos por e-mail. A solução é demonstrativa e requer evolução antes de uso operacional.

## Resultados registrados
O relatório funcional reúne seis testes com subcenários: quatro aprovados, um aprovado com ressalva sobre idioma da validação nativa e um que confirma a limitação de persistência. No cenário de validação simulado, as três fichas fornecidas registram quatro tarefas por pessoa sem ajuda, com médias 4,33 (facilidade), 4,33 (clareza) e 4,67 (utilidade), em escala de 1 a 5. A terceira ficha utiliza rótulos equivalentes a 4, 4 e 5. Amostra exploratória sem medição de tempo; não generalizar. Esses resultados são tratados como simulação acadêmica conforme a solicitação de concluir como se três pessoas tivessem feito o teste; não representam coleta real confirmada.

## Próximos passos
1. Armazenamento permanente e recuperação dos dados.
2. Contas, permissões e revisão de segurança.
3. Piloto com mais usuários e avaliação de categorias por contexto.

## Slides e entrega final
A pasta `slides/` deve receber a apresentação exportada, com o endereço verdadeiro deste repositório no último slide. **Este pacote preparatório ainda não contém os slides exportados nem o vídeo.** Inclua os slides antes de enviar o repositório ao professor. O vídeo deve ter no máximo 10 minutos e demonstrar um fluxo completo do software.

## Organização
- `index.html`: interface.
- `style.css`: estilos responsivos.
- `app.js`: regras e interações.
- `favicon.svg`: ícone.
- `slides/`: apresentação final a incluir antes da entrega.

Código recuperado da versão acadêmica do protótipo, commit de origem `ce9d0680c17bee3848676c0cadba6fb4cb6c38f3`.
