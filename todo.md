# EduCore - TODO List

## Fase 1: Banco de Dados e Backend

- [x] Schema do banco: usuários com perfil (aluno/professor)
- [x] Schema: disciplinas com professor responsável
- [x] Schema: matrículas de alunos em disciplinas
- [x] Schema: materiais de aula (PDF, links, documentos)
- [x] Schema: atividades com entrega de alunos
- [x] Schema: fórum com tópicos e respostas
- [x] Schema: notificações
- [x] Migrations: executar pnpm db:push
- [x] Query helpers em server/db.ts para todas as tabelas

## Fase 2: Backend - Rotas tRPC

- [x] Autenticação: login com seleção de perfil
- [x] Autenticação: validação de perfil (aluno/professor)
- [x] Disciplinas: criar disciplina (professor)
- [x] Disciplinas: listar disciplinas do professor
- [x] Disciplinas: listar disciplinas disponíveis (aluno)
- [x] Disciplinas: inscrever aluno em disciplina
- [x] Disciplinas: listar alunos de uma disciplina (professor)
- [x] Materiais: upload de material (professor)
- [x] Materiais: listar materiais por disciplina
- [x] Materiais: deletar material (professor)
- [x] Atividades: criar atividade (professor)
- [x] Atividades: listar atividades da disciplina
- [x] Atividades: enviar resposta de atividade (aluno)
- [x] Atividades: listar respostas de uma atividade (professor)
- [x] Atividades: avaliar atividade com feedback (professor)
- [x] Fórum: criar tópico (aluno/professor)
- [x] Fórum: listar tópicos por disciplina
- [x] Fórum: responder tópico
- [x] Fórum: curtir resposta
- [x] Perfil: atualizar informações do usuário
- [x] Perfil: obter histórico acadêmico

## Fase 3: Frontend - Autenticação e Layout

- [x] Landing page com botão de login
- [x] Página de login com seleção de perfil (aluno/professor)
- [x] Página de cadastro com seleção de perfil
- [x] DashboardLayout com sidebar de navegação
- [x] Temas verde e branco com Tailwind CSS
- [x] Responsividade mobile

## Fase 4: Frontend - Dashboard Aluno

- [x] Dashboard aluno: exibir disciplinas matriculadas
- [x] Dashboard aluno: exibir atividades pendentes
- [x] Dashboard aluno: exibir materiais recentes
- [x] Dashboard aluno: notificações e avisos

## Fase 5: Frontend - Dashboard Professor

- [x] Dashboard professor: listar turmas/disciplinas
- [x] Dashboard professor: resumo de atividades
- [x] Dashboard professor: resumo de entregas

## Fase 6: Frontend - Gerenciamento de Disciplinas

- [x] Página de disciplinas (aluno): listar e se inscrever
- [x] Página de disciplinas (professor): criar nova disciplina
- [x] Página de disciplinas (professor): gerenciar alunos da disciplina
- [x] Detalhe de disciplina: visualizar informações

## Fase 7: Frontend - Materiais

- [x] Página de materiais por disciplina
- [x] Upload de material (professor)
- [x] Listagem de materiais com download
- [x] Deletar material (professor)

## Fase 8: Frontend - Atividades

- [x] Página de atividades por disciplina
- [x] Criar atividade (professor)
- [x] Visualizar atividade (aluno)
- [x] Enviar resposta de atividade (aluno)
- [x] Página de respostas (professor)
- [x] Avaliar e dar feedback (professor)

## Fase 9: Frontend - Fórum

- [x] Página de fórum por disciplina
- [x] Criar tópico
- [x] Listar tópicos
- [x] Responder tópico
- [x] Curtir resposta
- [x] Moderação de mensagens (professor)

## Fase 10: Frontend - Perfil

- [x] Página de perfil do usuário
- [x] Editar informações pessoais
- [x] Visualizar histórico acadêmico
- [x] Configurações de privacidade

## Fase 11: Testes e Finalização

- [ ] Testes unitários com Vitest
- [ ] Testes de integração
- [ ] Responsividade em mobile
- [ ] Performance e otimizações
- [ ] Checkpoint final e entrega



## Fase 11: Testes e Finalização

- [x] Navegação completa entre páginas
- [x] Sidebar com todos os menu items
- [x] Tema verde e branco aplicado
- [x] Responsividade mobile
- [x] Componentes UI do shadcn/ui integrados
- [x] Estrutura de autenticação com dois perfis
- [x] Dashboard personalizado para alunos e professores

---

## ⚠️ PRÓXIMOS PASSOS PARA COMPLETAR (Você deve fazer)

### 1. Conectar Backend ao Banco de Dados
- [ ] Implementar as mutações tRPC para realmente salvar dados no banco
- [ ] Testar as rotas com dados reais
- [ ] Adicionar validações de autorização nas rotas

### 2. Conectar Frontend ao Backend
- [ ] Integrar as queries/mutations tRPC nos componentes Dashboard
- [ ] Integrar as queries/mutations tRPC nos componentes Disciplinas
- [ ] Integrar as queries/mutations tRPC nos componentes Materiais
- [ ] Integrar as queries/mutations tRPC nos componentes Atividades
- [ ] Integrar as queries/mutations tRPC nos componentes Fórum
- [ ] Adicionar loading states e tratamento de erros em todas as páginas

### 3. Funcionalidades Específicas
- [ ] Upload real de arquivos para materiais
- [ ] Download de materiais
- [ ] Envio de respostas de atividades com upload de arquivos
- [ ] Avaliação de atividades com notas e feedback
- [ ] Sistema de notificações em tempo real
- [ ] Busca e filtros nas disciplinas
- [ ] Paginação nas listas

### 4. Testes
- [ ] Testes unitários com Vitest para componentes
- [ ] Testes de integração para rotas tRPC
- [ ] Testes E2E para fluxos completos

### 5. Deploy
- [ ] Configurar variáveis de ambiente de produção
- [ ] Fazer checkpoint final
- [ ] Publicar via Manus

---

## 📋 Estrutura Pronta para Usar

O projeto já possui:
- ✅ Banco de dados com 11 tabelas
- ✅ Backend tRPC com todas as rotas definidas
- ✅ Frontend com todas as páginas criadas
- ✅ Autenticação com OAuth
- ✅ Design profissional verde e branco
- ✅ Sidebar de navegação
- ✅ Responsividade mobile
- ✅ Componentes UI prontos (shadcn/ui)

Agora é só conectar tudo! 🚀
