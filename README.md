# 📅 Calendário RDK

Calendário compartilhado do grupo de adolescentes **RDK**. Arquivo único: [`index.html`](index.html).

- **Visões**: semana, mês e ano
- **Encontro fixo** toda sexta 20:00–22:30, gerado automaticamente o ano inteiro
- **7 tipos de evento** com cor e ícone próprios + **4 públicos** (todos / só líderes / só voluntários / equipe)
- **Observações** em cada evento
- **Área logada**: qualquer pessoa com o link **visualiza**; só quem tem conta de líder **edita**
- **Exportar .ics**: cada pessoa adiciona os eventos no calendário do próprio celular
- **Backup .json**, versão para impressão, busca e filtros por tipo/público

---

## 1. Publicar o link (GitHub Pages)

1. Abra <https://github.com/pedrodolloleonardo-droid/calendario-rdk/settings/pages>
2. Em *Build and deployment* → **Source**: `Deploy from a branch`
3. Em **Branch**: `main` · pasta `/ (root)` → **Save**
4. Aguarde de 1 a 2 minutos (a aba mostra "Your site is live at…")
5. O link do calendário é:

```
https://pedrodolloleonardo-droid.github.io/calendario-rdk/
```

Esse é o link para mandar no grupo do WhatsApp.

> Sempre que houver uma atualização neste repositório, o site se atualiza sozinho em ~1 minuto.

---

## 2. Criar o banco de dados (Supabase — grátis)

Sem esta etapa, o calendário funciona **só no aparelho de quem abriu** e o acesso de edição é por um PIN simples. Com ela, todos veem o mesmo calendário e a edição passa a exigir **conta e senha de verdade**.

### 2.1 Criar o projeto

1. Acesse [supabase.com](https://supabase.com) → **Start your project** (login com GitHub)
2. **New project** → nome `rdk` → defina a senha do banco → região **South America (São Paulo)** → **Create**
3. Aguarde ~2 minutos

### 2.2 Criar a tabela e as regras de acesso

Menu lateral → **SQL Editor** → **New query** → cole tudo e rode:

```sql
create table if not exists rdk_calendario (
  id text primary key,
  dados jsonb not null,
  ts bigint not null default 0,
  atualizado_em timestamptz default now()
);

alter table rdk_calendario enable row level security;

-- QUALQUER PESSOA COM O LINK PODE LER
create policy "leitura publica" on rdk_calendario
  for select to anon, authenticated using (true);

-- SÓ QUEM ESTÁ LOGADO PODE ESCREVER
create policy "insercao de lideres" on rdk_calendario
  for insert to authenticated with check (true);

create policy "edicao de lideres" on rdk_calendario
  for update to authenticated using (true) with check (true);
```

É isso que faz a separação valer **no servidor**, e não só na tela: mesmo que alguém abra o código da página, sem estar logado o banco recusa qualquer gravação.

### 2.3 Pegar as chaves

**Project Settings** → **API**:

- **Project URL** — algo como `https://abcdefgh.supabase.co`
- **anon / public key** — a longa, que começa com `eyJ...`

> Nunca use a chave **service_role**. A `anon` é feita para ficar visível no navegador; quem protege a edição são as regras acima.

### 2.4 Deixar todo mundo já conectado

Abra o `index.html`, procure logo no começo do `<script>`:

```js
const NUVEM_PADRAO = { url:'', key:'' };
```

e preencha:

```js
const NUVEM_PADRAO = { url:'https://abcdefgh.supabase.co', key:'eyJhbGciOi...' };
```

Salve e faça o commit. Pronto: **qualquer pessoa que abrir o link já cai no calendário conectado**, sem configurar nada.

*(Alternativa sem mexer no código: entrar no modo líder → ⚙️ → *Sincronizar entre todos* → colar os dois campos. Mas aí cada aparelho precisaria fazer isso, então prefira preencher no arquivo.)*

---

## 3. Contas de líder

### 3.1 Criar a sua

1. Abra o calendário → toque no cadeado 🔒
2. **Criar conta** → e-mail e senha (mínimo 6 caracteres) → **Criar conta**
3. Se o Supabase pedir confirmação, abra o link enviado no seu e-mail e volte

Para **não** exigir confirmação de e-mail (mais simples para o grupo): no Supabase → **Authentication** → **Sign In / Providers** → **Email** → desligue *Confirm email*.

### 3.2 Dar acesso aos outros líderes

Cada líder abre o link, toca em 🔒 → **Criar conta**. Pronto — ele passa a poder editar.

### 3.3 ⚠️ Fechar o cadastro depois (importante)

Enquanto o cadastro estiver aberto, **qualquer pessoa com o link pode criar uma conta e editar**. Assim que todos os líderes estiverem cadastrados:

**Authentication** → **Sign In / Providers** → **Email** → desligue **Allow new users to sign up**

A partir daí, novas contas só pelo painel do Supabase (**Authentication** → **Users** → *Add user*).

---

## 4. Quem pode o quê

| | Sem conta (link público) | Líder logado |
|---|---|---|
| Ver semana, mês e ano | ✅ | ✅ |
| Ver observações dos eventos | ✅ | ✅ |
| Filtrar e buscar | ✅ | ✅ |
| Adicionar ao calendário do celular (.ics) | ✅ | ✅ |
| Imprimir | ✅ | ✅ |
| Criar, editar e excluir eventos | ❌ | ✅ |
| Mudar o encontro fixo da semana | ❌ | ✅ |
| Trocar nome e logo do grupo | ❌ | ✅ |
| Backup e restauração | ❌ | ✅ |

---

## 5. Uso no dia a dia

| Tarefa | Como fazer |
|---|---|
| Entrar como líder | 🔒 no topo → e-mail e senha |
| Sair | 🔓 no topo (ou ⚙️ → *Sair desta conta*) |
| Criar evento | Botão **＋ Evento** (ou toque no dia) |
| Cancelar **uma** sexta específica | Abra aquela sexta → ✏️ Editar → 🗑️ — as outras semanas continuam |
| Mudar o horário de **todas** as sextas | ⚙️ → *Encontro fixo da semana* |
| Sexta com pizzada | Abra aquela sexta → ✏️ Editar → tipo **Pizzada**, fim 23:30 |
| Acampamento (vários dias) | Novo evento → preencha *Data de início* e *Termina em* |
| Evento só de líderes | Qualquer tipo + público **Só líderes** |
| Adolescente salvar no celular | Abrir evento → **📲 Adicionar ao meu calendário** |
| Imprimir o mês para o mural | ⚙️ → **🖨️ Imprimir** |
| Backup | ⚙️ → **💾 Backup (.json)** |

O calendário se atualiza sozinho a cada 30 segundos, então o que um líder cria aparece no celular dos outros sem ninguém precisar recarregar.

---

## 6. Privacidade

O link é público. **Não cadastre** telefone, endereço residencial, nome completo ou foto de adolescente. O público do grupo é formado por menores de idade — endereço de casa onde acontece grupo pequeno deve ficar no combinado do grupo, não no calendário aberto.

---

## 7. Personalizar

- **Nome e logo do grupo**: ⚙️ → *Identidade do grupo*
- **Cores e tipos de evento**: no `index.html`, blocos `TIPOS` e `PUBLICOS` no início do `<script>`
