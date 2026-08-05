## 🧱 Passo 2: Adicione contexto e restrições

Nesta etapa, você vai incluir informações de apoio, limites e cuidados para orientar melhor a resposta da IA.

## ✍️ O que fazer

- **Quais dados estarão disponíveis?** Bases de dados operacionais de atendimento contendo ID da chamada, ID do cliente (anonimizado), data e horário, canal de atendimento, produto abordado, nota de pesquisa (NPS, CSAT, CES de 1 a 10), assunto e a transcrição completa do feedback/atendimento.
- **Quais colunas ou campos existem?** `id_atendimento`, `id_cliente`, `data_hora`, `canal_atendimento`, `produto_servico`, `nota_satisfacao`, `assunto_principal`, `transcricao_feedback`.
- **Que cuidados a IA deve ter ao lidar com feedbacks bancários?** 
  - Proteger dados sensíveis (LGPD), realizando a descaracterização ou omissão automática de nomes, CPFs ou dados financeiros restritos.
  - Classificar casos ambíguos, incompletos ou com risco de alucinação como **"Pendente de Análise Humana"** para supervisão da equipe de CX.
  - Quando questionada sobre dados indisponíveis na base (ex: infraestrutura de TI ou custos), orientar o gestor sobre qual área interna ele deve consultar.

---

## 📋 Modelo Adaptado

Contexto: Estou trabalhando com feedbacks e transcrições de atendimentos de clientes bancários relacionados a produtos (Pix, cartão, conta), serviços e canais digitais (App, Chat, Telefone).

Dados disponíveis: A base contém ID do atendimento, ID do cliente, data/horário, canal, produto citado, assunto tratado, nota de satisfação (1 a 10 - NPS/CSAT/CES) e a transcrição do feedback.

Critérios de análise: A IA deve classificar os feedbacks por sentimento (Positivo, Neutro, Negativo, Crítico), grau de urgência (Baixo, Médio, Alto), produto citado, canal de atendimento e causa-raiz do problema.

Cuidados e restrições:
- **Uso exclusivo de dados:** Responda apenas com base nas informações fornecidas; não invente números, causas ou estatísticas.
- **Proteção de Dados (LGPD):** Omitir ou anonimizar qualquer informação pessoal sensível dos clientes.
- **Tratamento de Incertezas:** Casos com dados insuficientes ou transcrições ambíguas devem ser marcados como "Pendente de Análise Humana" para revisão manual da equipe.
- **Roteamento de Escopo:** Caso o gestor solicite dados fora do escopo do agente, oriente-o a buscar a área responsável (ex: TI, Compliance, Operações).
- **Linguagem:** Use linguagem simples, direta e executiva, focada na tomada de decisão rápida.