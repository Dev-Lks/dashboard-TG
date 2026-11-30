# Agendamento de Doação de Sangue — TG 11

Aplicação web desenvolvida para gerenciar o agendamento de doação de sangue dos atiradores e monitores do Tiro de Guerra 11 (Ituiutaba-MG), além do controle de missões e exportação de relatórios.

## Arquitetura e regras de negócio

- **Limite rígido de 15 vagas por data:** garantido diretamente no PostgreSQL pela função transacional `create_appointment` (`SECURITY DEFINER` com `SELECT FOR UPDATE`), evitando *race conditions* em acessos simultâneos.
- **Unicidade por voluntário:** índice parcial único impede mais de um agendamento confirmado ativo por atirador.
- **Privacidade:** rotas públicas (`/agendar`, `/meus-agendamentos`) consultam por NR + Nome de Guerra sem expor lista completa, telefone ou data de nascimento.
- **Painel administrativo (`/admin`):** autenticação via cookie `httpOnly`, gestão de datas/horários, missões, agendamentos e exportação de planilhas Excel (`.xlsx`).

## Stack

- **Frontend / Server Actions:** Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS 4, React Hook Form + Zod 4
- **Banco de dados:** Supabase (PostgreSQL) com migrations SQL em `supabase/migrations/`
- **Planilhas:** `xlsx` (importação) e `exceljs` (exportação)
- **Testes:** Vitest 3 (`89` testes em `14` arquivos)

## Estrutura principal

```text
app/
  /                   Página inicial
  /agendar            Fluxo público (busca -> confirmação -> data/horário)
  /meus-agendamentos  Consulta de agendamentos do voluntário
  /admin/             Painel protegido (datas, voluntários, agendamentos, missões)
lib/                  Regras de negócio, schemas Zod, auth e exportação Excel
supabase/migrations/  Schema SQL e função create_appointment
scripts/              Seed de voluntários (data/volunteers.csv)
```

## Desenvolvimento local

```bash
pnpm install
cp .env.example .env.local
# Preencha NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY,
# SUPABASE_SERVICE_ROLE_KEY, ADMIN_PASSWORD e VERIFICATION_SECRET
```

Execute o schema em `supabase/migrations/001_initial_schema.sql` no Supabase e popule a base de voluntários:

```bash
pnpm seed:volunteers
pnpm dev
```

## Validação

```bash
pnpm test
pnpm lint
pnpm build
```
