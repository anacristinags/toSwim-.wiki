# Telas do Sistema

 Voltar para a [Home](Home.md).


## Telas planejadas × entregues

As telas planejadas vêm do documento de requisitos. Detalhes por critério estão em [Planejado × Entregue](Planejado-x-Entregue.md).

| Tela | No documento? | Rota | Título exibido | Acesso |
|---|---|---|---|---|
| Login | Sim | `/login` | Entrar no toSwim | Pública |
| Cadastro | Só em "Possíveis melhorias" | `/cadastro` | Criar Conta no toSwim | Pública |
| Tela Inicial | Sim | — **não entregue** | — | — |
| Ficha de Treino | Sim | `/fichas` (a rota `/` redireciona para cá) | Fichas de Treino Base | Autenticada |
| Execução do treino | Sim | `/treino-execucao` | Execucao do Treino do Dia | Autenticada |
| Histórico de Treinos | Sim | `/historico` | Historico de Treinos | Autenticada |
| Metas | Sim | `/metas` | Metas de Tempo | Autenticada |
| Detalhe da Meta | Sim | — **não entregue** | — | — |
| Configuração da Piscina | Não (piscina prevista como critério do Login) | `/piscina` | Configuracao da Piscina | Autenticada |


### Banco de Dados

<img width="1603" height="914" alt="Image" src="https://github.com/user-attachments/assets/31a52608-fe54-4c2f-a5b4-39e39af203f3" />

<!-- ![Layout geral com menu lateral](images/telas/NOME-DO-ARQUIVO.png) -->

### Login (`/login`)

- **Elementos:** campos de e-mail e senha e botão "Entrar". O botão fica desabilitado com campos vazios. Credenciais inválidas exibem o alerta "Email ou senha inválidos". Após o login, a tela respeita o parâmetro `redirect`.
- **Diferenças em relação ao documento:** o login leva a `/fichas`, não à tela inicial. A escolha da piscina não fica no login.
- **Casos:** [UI-LOGIN-001](Casos-de-Teste.md#ui-login-001) a [UI-LOGIN-005](Casos-de-Teste.md#ui-login-005).
- **Screenshot:** _pendente_.

<!-- ![Tela de login](images/telas/NOME-DO-ARQUIVO.png) -->

### Cadastro (`/cadastro`)

- **Elementos:** formulário de cadastro com confirmação de senha. O botão fica desabilitado enquanto o formulário é inválido.
<img width="987" height="919" alt="Image" src="https://github.com/user-attachments/assets/79520811-de58-4a11-b218-f7af51705ade" />

<!-- ![Tela de cadastro](images/telas/NOME-DO-ARQUIVO.png) -->

### Fichas de Treino Base (`/fichas`)

- **Elementos:**
  - cards das fichas ativas, com o chip "Piscina: 25m/50m" e o contador "Fichas: X / 5 Ativas";
  - diálogo "Criar Nova Ficha Base", com piscina de 25 ou 50 metros;
  - diálogo "Adicionar Serie ao Treino";
  - ações para duplicar e excluir a ficha e para duplicar e remover séries;
  - mensagem de limite ao atingir 5 fichas ativas.
- **Diferenças em relação ao documento:** a ficha pode ser salva sem séries. As séries entram por diálogo, depois que a ficha já foi criada.
- **Casos:** [UI-FICHA-001](Casos-de-Teste.md#ui-ficha-001) a [UI-FICHA-005](Casos-de-Teste.md#ui-ficha-005), [FICHA-017](Casos-de-Teste.md#ficha-017), [SERIE-010](Casos-de-Teste.md#serie-010).
<img width="965" height="913" alt="Image" src="https://github.com/user-attachments/assets/8a808b04-d761-4761-8bd6-0625767d1b03" />

<!-- ![Fichas de treino base](images/telas/NOME-DO-ARQUIVO.png) -->

### Execução do Treino do Dia (`/treino-execucao`)

- **Elementos:**
  - seção "Escolha a Ficha para Treinar Hoje", com a seleção da ficha base e o título do treino do dia;
  - botão "Iniciar Treino na Piscina", desabilitado sem configuração de piscina;
  - registro do tempo de cada tiro e finalização do treino.
- **Diferenças em relação ao documento:** existe apenas o treino comum. Não há treino de meta de distância, edição de distância, adição de séries nem vínculo com a meta.
- **Casos:** [TREINO-015](Casos-de-Teste.md#treino-015) e o teste sem ID `ui/treinos.spec.ts:18` ([lista](Casos-de-Teste.md#testes-automatizados-sem-id-na-matriz)).
<img width="586" height="915" alt="Image" src="https://github.com/user-attachments/assets/3096b8e2-d770-48fd-a863-b1b2200bbef5" />

<img width="565" height="921" alt="Image" src="https://github.com/user-attachments/assets/40b47e1f-bf5a-495e-b578-c91adb56a087" />

<!-- ![Execução do treino do dia](images/telas/NOME-DO-ARQUIVO.png) -->

### Metas de Tempo (`/metas`)

- **Elementos:**
  - cards de meta com tipo de nado, piscina e percentual de progresso;
  - abas de filtro por status (Todas, Ativas e Concluídas);
  - diálogo "Criar Meta de Tempo";
  - botão "Nova Meta", desabilitado quando não há séries.
- **Diferenças em relação ao documento:** não há tipos de meta (distância ou velocidade). A criação usa um diálogo. Não há tela de detalhe.
- **Casos:** [META-012](Casos-de-Teste.md#meta-012), [META-016](Casos-de-Teste.md#meta-016), [META-017](Casos-de-Teste.md#meta-017) e os testes sem ID `ui/metas.spec.ts:6` e `:15`.
<img width="1906" height="913" alt="Image" src="https://github.com/user-attachments/assets/317f2143-8271-4d57-9ac8-6f39b2cf6a40" />

<!-- ![Metas de tempo](images/telas/NOME-DO-ARQUIVO.png) -->

### Histórico de Treinos (`/historico`)

- **Elementos:**
  - tabela de treinos concluídos, com as colunas "Data", "Distancia Total", "Tempo Total" e "Pace Medio" (/100m) e o chip de piscina;
  - filtros por título e por data;
  - diálogo de detalhe com as séries e a marcação "Fora do pace médio".
- **Diferenças em relação ao documento:** não há filtro por tipo de nado nem distância total acumulada.
- **Casos:** [HIST-005](Casos-de-Teste.md#hist-005), [HIST-007](Casos-de-Teste.md#hist-007) e os testes sem ID `ui/historico.spec.ts:57` e `:67`.

<img width="826" height="919" alt="Image" src="https://github.com/user-attachments/assets/ce835418-f62e-4769-af27-6fac7be39ca9" />

<img width="907" height="917" alt="Image" src="https://github.com/user-attachments/assets/bb678f6b-d7d2-4eff-bc27-819326b1c68a" />

<!-- ![Histórico de treinos](images/telas/NOME-DO-ARQUIVO.png) -->

### Configuração da Piscina (`/piscina`)

- **Elementos:** seções "Tamanho da Piscina" e "Modo de Contagem Padrao". O cabeçalho reflete o tamanho salvo.
- **Casos:** [PISC-008](Casos-de-Teste.md#pisc-008) e os testes sem ID `ui/piscina.spec.ts:5`, `:19` e `:51`.
<img width="988" height="913" alt="Image" src="https://github.com/user-attachments/assets/0a184293-94d9-4472-914c-10a38444267e" />

<!-- ![Configuração da piscina](images/telas/NOME-DO-ARQUIVO.png) -->

## Telas planejadas e não entregues

- **Tela Inicial:** resumo das fichas, metas ativas e evolução recente, com atalhos. Não há rota no frontend. A API tem `GET /dashboard/resumo`.
- **Detalhe da Meta:** progresso, estimativa de alcance, execuções relacionadas e histórico filtrado. Não há rota no frontend.

Como essas telas não existem, **não há prints a incluir** para elas.

## Funcionalidades sem tela

As métricas e a evolução (`/dashboard/resumo`, `/metricas/pace-medio`, `/metricas/melhores-tempos`) existem na API, mas **não têm rota no frontend**. O progresso da meta (`/metas/{id}/progresso`) aparece na tela de Metas.
