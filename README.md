# Agente IA Supabase — CRUD e Controle de Estoque (`int4`)

Fluxo de automação no **n8n** integrado ao **Supabase** (projeto `ioqphmgwnepuijjhrmpk`, tabela `produtos`) e ao modelo **Gemini 3.1 Flash Lite** (`models/gemini-3.1-flash-lite`) para operações de **Create, Read, Update e Delete** com gestão de estoque, tratamento de homónimos e confirmação antes de excluir.

## Regras implementadas no agente
- **Verificação de homónimos antes de atualizar (`Update`):** consulta os registos primeiro (`Buscar todos os produtos (Get Many)` ou `Ler ou Busca produto por ID`). Se houver mais de um registo correspondente, lista os **IDs**, nomes (`produto`), EAN, preço e **estoque** para o utilizador escolher qual **ID** atualizar[cite: 2].
- **Confirmação obrigatória antes de excluir (`Delete`):** exibe os dados do item e pede confirmação explícita antes de chamar `Delete registro do Banco de Dados por ID`[cite: 2].
- **Controle de estoque (`estoque` - `int4`):** inclui o campo `estoque` (inteiro) no cadastro (`Create`), na consulta (`Read`) e na atualização (`Update`)[cite: 2].
- **Chat público:** habilitado via nó `Quando uma mensagem for recebida` (`public: true`) para acesso pelo navegador no telemóvel ou PC[cite: 2].

## Estrutura da tabela `produtos` no Supabase
- `id` (`int8`, chave primária)
- `created_at` (`timestamptz`)
- `produto` (`text`)
- `preco` (`float4`)
- `ean` (`int8`)
- `estoque` (`int4`, valor padrão `0`)

## Como usar no n8n
1. Importe o ficheiro `.json` do workflow no **n8n**[cite: 2].
2. Verifique as credenciais do **Google Gemini** e do **Supabase** nos nós correspondentes[cite: 2].
3. Salve e mantenha o workflow **Published / Active**[cite: 2].
4. Abra o nó **Quando uma mensagem for recebida** e copie a **Chat URL** pública para testar no telemóvel[cite: 2].

5. Para aprofundar o aprendizado após concluir o fluxo base:

Instrua o Agent para que ao atualizar ele verifique para qual registro deve acontecer, lembrando que podemos ter homônimos.
Instrua o agente no System Message a sempre pedir confirmação ao usuário antes de acionar a ferramenta delete.
Adicione a coluna estoque (int4) no Supabase e atualize as ferramentas de cadastro, consulta e atualização no n8n para gerenciar também a quantidade de itens.

Ative o workflow e compartilhe a URL pública do chat para testar o agente pelo celular.
