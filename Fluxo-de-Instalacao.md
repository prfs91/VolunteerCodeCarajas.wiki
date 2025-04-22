# 🔄 Fluxos Importantes

| 🏡 [Home](Home)             |
|--------------------------|

> **Guia introdutório para novos colaboradores e desenvolvedores do projeto VolunteerCodeCarajas**.
Este documento serve como mapa inicial para entender os principais fluxos de trabalho envolvidos no desenvolvimento local, colaboração e manutenção do sistema.

## 🧬 Como clonar o projeto
**Descrição:**
Neste tópico, explicaremos como **fazer uma cópia local do repositório do projeto hospedado no GitHub**, usando a ferramenta **Git**, que é um sistema de controle de versão. Clonar significa copiar todo o histórico e arquivos do projeto para o seu computador, para que você possa editar, testar e contribuir com segurança.
Inclui a instalação do Git, comandos básicos, e a entrada no diretório correto do projeto.

🔗 [Veja mais aqui](./Como-clonar-o-projeto)

## ⚙️ Como configurar o `.env` local
**Descrição:**
Este tópico trata da criação e configuração do arquivo `.env`, que armazena **variáveis de ambiente** usadas pelo Django (framework web do projeto).
Variáveis de ambiente são informações sensíveis ou específicas do ambiente (como senhas, nome do banco de dados, chave secreta do Django) que **não devem ser incluídas diretamente no código-fonte**.
Explicaremos como criar esse arquivo, o que cada variável significa, e como evitar expô-lo ao público (por exemplo, ignorando ele no Git com `.gitignore`).

🔗 Veja mais aqui

---

## 🐳 Implantação com Docker
**Descrição:**
Aqui você aprenderá como executar o projeto usando o **Docker**, uma tecnologia que empacota todo o ambiente de desenvolvimento (banco de dados, servidor, etc.) em "containers", que são como mini máquinas virtuais.
Esse fluxo é útil para garantir que todos os colaboradores usem o mesmo ambiente, evitando o clássico “na minha máquina funciona”.
Será explicado o papel do `docker-compose` (orquestrador dos containers), como subir e parar o ambiente, e como interagir com o Django e o banco de dados dentro dos containers.

🔗 Veja mais aqui

---

## 🔁 Manutenção e atualizações locais
**Descrição:**
Este fluxo detalha como manter seu ambiente local sincronizado com as atualizações feitas por outros colaboradores no repositório.
Inclui comandos para:

- **Atualizar o código** (`git pull`)
- **Atualizar dependências** (com `pip`)
- **Executar e aplicar migrações** do banco de dados (Django usa migrações para atualizar a estrutura das tabelas)
- **Rodar testes automáticos** para garantir que nada foi quebrado após alterações

Também abordamos boas práticas para não acumular conflitos e manter o ambiente limpo e funcional.

🔗 Veja mais aqui

---

## 🖥️ Ambiente recomendado (VS Code + extensões)
**Descrição:**
Recomendações para configurar o **Visual Studio Code (VS Code)** como editor principal, com **extensões que ajudam na produtividade e qualidade do código**.
Explicamos por que o VS Code é adequado para projetos Python/Django, como configurar formatação automática com ferramentas como **Black** ou **Prettier**, uso do **GitLens** para visualizar histórico de alterações, e o suporte a arquivos `.env` com destaque de sintaxe.
Incluímos também sugestões para personalizar a experiência no editor e evitar erros comuns.

🔗 Veja mais aqui

---

## ✅ Checklist de primeiros passos
**Descrição:**
Uma lista com todas as etapas mínimas para começar a contribuir com o projeto do zero.
Serve como guia rápido para garantir que o colaborador:

- Tem o ambiente correto instalado
- Clonou e configurou o projeto corretamente
- Consegue rodar o servidor localmente
- Está pronto para começar a codar, testar e contribuir com pull requests

Cada item é explicado com base em sua importância no ciclo de desenvolvimento.

🔗 Veja mais aqui

---

> ⚠️ **Este Wiki está em construção.**  
> Ainda estou estruturando os conteúdos e links. Algumas páginas podem estar vazias ou indisponíveis.  
> Esta é uma versão inicial da estrutura e pode ser atualizada conforme o projeto evolui.

---

**Última modificação em:** 2025/04/22
