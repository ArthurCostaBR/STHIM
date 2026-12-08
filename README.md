# STHIM – Sistema de Transporte Hospitalar Intermunicipal

Aplicação web em **Django** para organizar o transporte de pacientes para consultas e tratamentos em outros municípios.


## Sumário

1. [Tecnologias](#tecnologias)
2. [Como rodar localmente](#como-rodar-localmente)
3. [Testes](#testes)
4. [Deploy](#deploy)
5. [Estrutura do projeto](#estrutura-do-projeto)
6. [Usuários, setores e permissões](#usuários-setores-e-permissões)
7. [Fluxos principais](#fluxos-principais)
8. [Histórico de rotas concluídas](#histórico-de-rotas-concluídas)
9. [Relatórios em PDF](#relatórios-em-pdf)
10. [Auditoria](#auditoria)
11. [Front-end](#front-end)


## Tecnologias

| Item | Versão / uso |
|---|---|
| Python | 3.13 |
| Django | 6.1 |
| Banco de dados | PostgreSQL |
| PDFs | ReportLab |
| Arquivos estáticos em produção | WhiteNoise |
| Servidor de produção | Gunicorn |
| Configuração | `python-dotenv` (arquivo `.env`) e `dj-database-url` |


## Como rodar localmente

Pré-requisitos: Python 3.13 e um PostgreSQL rodando.

```powershell
python3 -m venv .venv
```

```powershell
source venv/bin/activate
```

```powershell
pip install -r requirements.txt
```

Crie o arquivo `.env` na raiz do projeto a partir do `.env.example`:

Depois, a partir da raiz do projeto:

```powershell
python main/manage.py migrate
```

```powershell
python main/manage.py createsuperuser
```

```powershell
python main/manage.py runserver
```

Novos usuários criados pela tela de cadastro nascem **inativos**: um superusuário precisa ativá-los no admin (`/admin/`).


## Testes

A suíte usa o `TestCase` do Django e precisa do PostgreSQL.

```powershell
python3 main/manage.py test
```


## Deploy

O script `build.sh` faz o build:

1. instala as dependências;
2. roda `collectstatic`;
3. roda `migrate`.


## Estrutura do projeto

```
sthim/
├── build.sh               # script de build para deploy
├── requirements.txt
└── main/                  # raiz do projeto Django
    ├── main/              # settings, urls, wsgi/asgi
    ├── core/              # código compartilhado
    ├── accounts/          # usuário customizado, login, cadastro e permissões
    ├── pages/             # página inicial
    ├── patients/          # pacientes e acompanhantes
    ├── fleet/             # veículos
    ├── motorists/         # motoristas
    ├── appointments/      # agendamentos de transporte
    ├── routes/            # rotas, rascunho, travas e histórico
    ├── reports/           # planilhas em PDF
    └── audit/             # registro de ações
```


## Usuários, setores e permissões

| Setor | Funcionalidades |
|---|---|
| Marcação | Pacientes, Agendamento de transporte, Gerenciamento de agendamentos |
| Administração | Rotas, Frota, Motoristas, Planilhas |
| Gestão | Planilhas |
| Superusuário | Todas |


## Fluxos principais

### 1. Login e cadastro de usuário

- **Cadastro** (`/signup/`): formulário em duas etapas, controladas pelo JavaScript. O usuário é criado inativo.
- **Login** (`/`): `LoginForm` limpa o CPF e chama `authenticate`. Se a senha estiver certa mas o usuário ainda estiver inativo, aparece "Seu cadastro ainda aguarda aprovação".

### 2. Pacientes

A mesma view (`patient_manage_view`) cadastra e edita.

**Travas de edição e exclusão:**

- Um paciente que está numa **rota ativa** (data de hoje ou futura), como paciente ou como acompanhante, não pode ser alterado nem excluído. A mensagem de erro traz links para as rotas que o prendem; o texto é montado por `routes/locks.py`.
- Para excluir, o paciente também não pode ter agendamentos futuros (`Patient.delete_blockers`).

### 3. Agendamento de transporte

- Os campos "Paciente" e "Acompanhantes" usam um seletor com busca. O JavaScript consulta `/appointments/patients/search/`, que devolve no máximo 15 pacientes.
- Validações do `AppointmentForm`:
  - a data não pode estar no passado;
  - o paciente não pode ser acompanhante de si mesmo;
  - o paciente e os acompanhantes não podem estar em outro agendamento na mesma data.
- Agendamentos de datas passadas, ou que já estão numa rota ativa, não podem ser alterados nem excluídos.

### 4. Cadastro de rota (setor Administração)

A montagem da rota acontece em **duas telas** e usa um **rascunho guardado na sessão** (`routes/drafts.py`). Assim, o usuário pode filtrar e paginar sem perder o que já escolheu.

1. **Tela 1 – `route_register_view`:** valida o `RouteForm` e salva os dados no rascunho. Se o usuário mudar a data, a seleção anterior é descartada.
   - O veículo é escolhido pelo seletor com busca (`/routes/vehicles/search/`).
   - A busca mostra só veículos funcionando e livres na data escolhida.
2. **Tela 2 – `route_selection_view`:** lista os agendamentos da data que estão livres (ou que já são desta rota, quando é uma edição). Cada envio do formulário atualiza o rascunho:
   - `shown` são os agendamentos que estavam na tela;
   - `appointments` são os marcados;
3. **Botão Cadastrar – `_register_route`:**
   - confere se há pelo menos um agendamento;
   - confere se pacientes + acompanhantes cabem no veículo;
   - valida o `RouteForm` de novo;
   - salva tudo numa transação. `assign_appointments` trava os agendamentos com `select_for_update`. Se outro usuário já tiver colocado algum deles em outra rota, a operação é cancelada com `AssignmentConflict`.
4. **Edição:** `route_edit_view` carrega uma rota existente no rascunho e reabre a tela 1. Rotas concluídas não podem ser editadas nem excluídas.
5. **Lixeira (`/routes/reset/`):** apaga o rascunho.
6. **Exclusão:** os agendamentos da rota voltam a ficar livres. O campo `route` tem `on_delete=SET_NULL`.

### 5. Frota e motoristas (setor Administração)

Funcionam como o cadastro de pacientes. Um veículo ou motorista que está em **rota ativa** não pode ser alterado nem excluído. A tela de motoristas também tem busca por nome ou CPF.


## Histórico de rotas concluídas

Depois que a data de uma rota passa, os dados dela são "congelados" na tabela `TransportRecord`. Isso é feito por `routes/services.py`:

- `freeze_due_routes()`:
  - para cada rota com data passada, cria um `TransportRecord` por pessoa transportada (`build_records`);
  - em seguida apaga os agendamentos e a rota;
  - também apaga os agendamentos passados que nunca entraram em uma rota.
- `ensure_history(request)` chama `freeze_due_routes`. Se der erro, registra no log, mostra uma mensagem ao usuário e retorna `False`. Nesse caso a operação que dependia do histórico **não é feita**.

`ensure_history` roda antes das operações que poderiam perder informação: alterar ou excluir um veículo, alterar ou excluir um motorista, excluir um paciente e gerar o relatório de pacientes transportados.


## Relatórios em PDF

Ficam no app `reports`:

- `pdf.py`: funções auxiliares sobre o ReportLab.
  - `p` e `cell` criam parágrafos com escape de HTML;
  - `data_table` monta tabelas com cabeçalho e linhas zebradas;
  - `render_pdf` gera o documento com título e rodapé.
- `builders.py`: monta cada documento.

| Relatório | Quem acessa | Conteúdo |
|---|---|---|
| Planilha de rota (`/reports/routes/<id>/`) | Rotas (Administração) | Dados da rota e lista de embarque, com os acompanhantes logo abaixo de cada paciente. |
| Relação de pacientes transportados | Planilhas | Lê o histórico (`TransportRecord`) de um período, com filtros de região, horário e comorbidade. Agrupa por dia e por rota e mostra os totais. |
| Relação da frota | Planilhas | Veículos com tipo, placa, vagas e situação. Pode filtrar por tipo. |


## Auditoria

`audit.services.log_action(user, action, instance)` cria um `AuditLog`. As views chamam essa função dentro da mesma transação da alteração. Assim, ou a alteração e o log são salvos juntos, ou nenhum dos dois é salvo.

Se o objeto tiver o método `audit_label()`, ele é usado como descrição, caso contrário, usa `str(instance)`.


## Front-end

Todo o comportamento do lado do cliente fica em `core/static/core/js/app.js`, sem dependências.

| Atributo | Comportamento |
|---|---|
| `data-dismiss` | Fecha uma mensagem. |
| `data-toggle-password` | Mostra ou oculta a senha. |
| `data-submit-once` / `data-loading-text` | Impede envio duplo do formulário e troca o texto do botão enquanto a página carrega. |
| `data-steps`, `data-step`, `data-step-next`, `data-step-note` | Formulário em etapas (cadastro de usuário). |
| `data-picker`, `data-search-url`, `data-date-source` | Transforma um `<select>` em um campo de busca com sugestões e "chips" dos itens escolhidos. |
| `data-selection-counter`, `data-selection-list`, `data-people` | Contador de agendamentos e pessoas × vagas na tela 2 da rota. |
