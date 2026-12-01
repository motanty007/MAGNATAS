# MAGNATAS
https://github.com/motanty007/MAGNATAS
# PROMPT COMPLETO — CRIAR MEU PRÓPRIO BOT DE DISCORD

Quero que você desenvolva um bot completo para Discord, com funcionalidades semelhantes às de bots profissionais de gerenciamento de servidores, como o Nick.

O bot será desenvolvido do zero, com código original, organizado, seguro e preparado para funcionar 24 horas por dia.

**Nome provisório do bot:** MeuNick

## 1. Tecnologias obrigatórias

Utilize:

- Node.js
- JavaScript
- Discord.js v14 ou versão estável compatível
- SQLite para banco de dados inicial
- dotenv para proteger informações privadas
- Slash Commands (/comandos)
- Embed Messages para mensagens organizadas

O projeto deve funcionar no Microsoft Visual Studio Code.

## 2. Sistema de registro de membros

Criar um sistema completo de registro:

- Comando `/registrar`
- Registro de nome e identificação
- Registro de ID do Discord
- Registro de ID do personagem
- Registro de quem realizou o cadastro
- Data e horário do registro
- Histórico de registros
- Consulta de membros registrados
- Editar informações de um registro
- Remover registro com permissão administrativa

Criar um sistema de registro automático quando um membro entrar no servidor, caso o administrador configure essa opção.

## 3. Sistema de cargos e hierarquia

Criar um sistema para:

- Adicionar cargos automaticamente
- Remover cargos automaticamente
- Configurar cargo de membro registrado
- Configurar cargos de administração
- Configurar cargos de moderação
- Configurar cargos de liderança
- Definir hierarquia de permissões
- Impedir que membros comuns executem comandos administrativos
- Impedir que o bot altere cargos acima da sua própria posição

Comandos:

`/cargo adicionar`

`/cargo remover`

`/cargo configurar`

`/cargo listar`

## 4. Sistema de apelidos automáticos

Criar um sistema de apelidos personalizados.

Exemplos:

- Nome do personagem
- Número de identificação
- Prefixo configurado pelo administrador
- Apelido automático após o registro

Comandos:

`/nick configurar`

`/nick alterar`

`/nick resetar`

`/nick modelo`

O administrador poderá configurar o formato do apelido, por exemplo:

`[ID] Nome Sobrenome`

## 5. Sistema de tags

Criar um sistema de tags para identificar membros.

Funções:

- Criar tags personalizadas
- Associar tags a cargos
- Configurar tags por categoria
- Adicionar e remover tags
- Exibir tags no registro
- Configurar tags automáticas

Comandos:

`/tag criar`

`/tag remover`

`/tag adicionar`

`/tag listar`

## 6. Sistema de blacklist e whitelist

Criar um sistema completo de blacklist e whitelist.

Blacklist:

- Adicionar usuário à blacklist
- Remover usuário da blacklist
- Informar motivo
- Registrar responsável
- Registrar data e horário
- Consultar histórico
- Impedir registro de usuários bloqueados, se configurado

Whitelist:

- Adicionar usuário
- Remover usuário
- Consultar status
- Registrar responsável
- Registrar motivo
- Configurar cargos autorizados

Comandos:

`/blacklist adicionar`

`/blacklist remover`

`/blacklist consultar`

`/whitelist adicionar`

`/whitelist remover`

`/whitelist consultar`

## 7. Sistema de moderação

Criar comandos de moderação:

`/ban`

`/unban`

`/kick`

`/mute`

`/unmute`

`/warn`

`/warnings`

`/clear`

`/lock`

`/unlock`

Todos os comandos devem exigir permissões apropriadas.

Cada punição deve registrar:

- Usuário punido
- Moderador responsável
- Motivo
- Data e horário
- Tipo de punição
- Duração, quando aplicável

## 8. Sistema de logs

Criar logs automáticos para:

- Entrada de membros
- Saída de membros
- Alteração de apelidos
- Alteração de cargos
- Registro de membros
- Punições
- Blacklist
- Whitelist
- Alterações de configuração
- Comandos administrativos

O administrador poderá configurar um canal diferente para cada categoria de log.

## 9. Sistema de advertências

Criar sistema de advertências:

- Aplicar advertência
- Remover advertência
- Consultar advertências
- Histórico completo
- Configurar limite de advertências
- Configurar punição automática após determinado número de advertências

## 10. Sistema de configuração

Criar comandos para configurar o bot dentro do próprio Discord.

Exemplos:

`/config canal-registro`

`/config canal-logs`

`/config cargo-membro`

`/config cargo-staff`

`/config apelido`

`/config tags`

`/config blacklist`

`/config whitelist`

Todas as configurações devem ser salvas no banco de dados e continuar funcionando após reiniciar o bot.

## 11. Sistema de painel administrativo

Criar um painel administrativo usando comandos slash e menus interativos do Discord.

O painel deve permitir:

- Configurar canais
- Configurar cargos
- Configurar registros
- Configurar logs
- Configurar tags
- Configurar blacklist
- Configurar whitelist
- Consultar estatísticas do servidor

## 12. Banco de dados

Criar banco de dados organizado para armazenar:

- Usuários registrados
- IDs do Discord
- IDs de personagens
- Apelidos
- Tags
- Blacklist
- Whitelist
- Advertências
- Punições
- Configurações do servidor
- Histórico administrativo

O banco de dados deve ser persistente e não perder informações quando o bot reiniciar.

## 13. Segurança

Implementar:

- Verificação de permissões em todos os comandos
- Proteção contra comandos executados por usuários não autorizados
- Proteção contra erros de hierarquia de cargos
- Validação de informações
- Tratamento de erros
- Proteção do token do bot
- Arquivo `.env`
- Arquivo `.gitignore`
- Prevenção contra comandos duplicados
- Registro de ações administrativas

Nunca colocar o token diretamente no código.

## 14. Estrutura do projeto

Organize o projeto da seguinte forma:

```text
MeuNick/
├── src/
│   ├── commands/
│   │   ├── registro/
│   │   ├── moderacao/
│   │   ├── cargos/
│   │   ├── tags/
│   │   ├── blacklist/
│   │   ├── whitelist/
│   │   └── configuracao/
│   ├── events/
│   ├── database/
│   ├── services/
│   ├── utils/
│   └── index.js
├── data/
├── .env
├── .gitignore
├── package.json
└── README.md
```

## 15. Instalação e inicialização

O projeto deve incluir:

- Arquivo package.json completo
- Dependências necessárias
- Comando para instalar dependências
- Comando para iniciar o bot
- Comando para registrar os slash commands
- Arquivo `.env.example`
- Tutorial de configuração
- Tutorial para criar o bot no Discord Developer Portal
- Tutorial para convidar o bot para o servidor
- Tutorial para configurar as permissões

## 16. Regras de desenvolvimento

Desenvolva o projeto por etapas.

Primeiro, crie a estrutura principal e faça o bot conectar ao Discord.

Depois, implemente o banco de dados.

Em seguida, implemente os sistemas de registro, cargos, tags, blacklist, whitelist, moderação e logs.

Não entregue apenas exemplos ou códigos incompletos.

Todos os comandos devem funcionar de verdade e estar conectados ao banco de dados.

Não utilize funções fictícias, botões sem ação ou comandos que apenas enviem mensagens sem realizar a operação solicitada.

Antes de finalizar, revise o código, corrija erros e explique como executar o projeto no Visual Studio Code.

Quero receber todos os arquivos necessários para ter meu próprio bot de Discord funcionando.

