1. Funcionalidade: Registro de Usuários
História de Usuário:
Como um novo usuário,
eu quero poder me registrar no sistema,
para que eu possa criar minha conta e começar a gerenciar meus gastos.

Regras de Negócio:
- O e-mail deve ser único, não podendo haver duplicidade de usuários.
- Todos os campos obrigatórios (nome, e-mail, senha) devem ser preenchidos.
- A senha deve ter no mínimo 8 caracteres, incluindo letras e números.
- O sistema deve validar o formato do e-mail antes do cadastro.

2. Funcionalidade: Login de Usuários
História de Usuário:
Como um usuário registrado,
eu quero poder realizar login no sistema,
para que eu tenha acesso às minhas informações e possa registrar e visualizar meus gastos.

Regras de Negócio:
- O login deve ser realizado utilizando e-mail e senha válidos.
- Após 3 tentativas de login incorretas, o sistema deve bloquear temporariamente o acesso por 15 min.
- O sistema deve manter a sessão ativa por tempo limitado(ex: 30 minutos de inatividade)
- Em caso de falha no login, o sistema deve informar credenciais incorretas sem expor dados sensíveis.

3. Funcionalidade: Registro de Gastos pelos Usuários
História de Usuário:
Como um usuário autenticado,
eu quero registrar meus gastos no sistema,
para que eu possa acompanhar e controlar minhas despesas diárias.

Regras de Negócio:
- Apenas usuários autenticados podem registrar gastos.
- Cada gasto deve conter valor, data, descrição e tipo.
- O valor do gasto deve ser maior que zero.
- A data do gasto não pode ser futura.
- O sistema deve associar o gasto ao usuário que o registrou.

4. Funcionalidade: Listar Total de Gastos do Usuário por Período e ou Tipo

História de Usuário:
Como um usuário,
eu quero visualizar o total dos meus gastos filtrando por período e/ou tipo,
para que eu possa para que eu possa analisar meus hábitos de consumo de forma mais detalhada.

Regras de Negócio:
- Apenas usuários autenticados podem visualizar seus totais.
- O usuário pode selecionar um ou mais filtros combinados (por período e/ou tipo).
- O sistema deve retornar apenas os gastos correspondentes aos filtros aplicados.
- O período padrão exibido deve ser o dia atual.
- O total deve ser calculado somando todos os gastos registrados pelo usuário diariamente.
- O sistema deve exibir o total mensal, total diário e o total por tipo de gasto.
- Deve ser possível visualizar o total gasto dentro do mês até o momento da solicitação da listagem.
- Os filtros devem ser opcionais — caso não sejam aplicados, todos os gastos do usuário devem ser exibidos.

