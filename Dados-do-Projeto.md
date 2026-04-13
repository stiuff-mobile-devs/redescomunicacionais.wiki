# 🚀 Projeto Redes Comunicacionais Locais 

Bem-vindo à documentação oficial do projeto! Este espaço centraliza todos os recursos necessários para o desenvolvimento, desde a gestão de tarefas até os padrões arquiteturais.

---

## 🔗 Links Essenciais

| Recurso | Descrição | Link |
| :--- | :--- | :--- |
| 📁 **Google Drive** | Apresentações, regras de Git, manuais de código e ativos. | [Acessar Drive](https://drive.google.com/drive/folders/1GpFvngir25uUIO9bjI2YRlqrnUHK1isl?usp=sharing) |
| 💻 **Repositório** | Link direto para o código-fonte no GitHub. | [GitHub Repo](https://github.com/stiuff-mobile-devs/redescomunicacionais) |
| 📋 **Trello** | Quadro Kanban com nossas atividades e progresso. | [Quadro RCL](https://trello.com/b/Y0Y9wunD/rcl) |
| 🎓 **Curso Introdutório** | Base de Flutter e setup (Recomendado até a Aula 1). | [Google Classroom](https://classroom.google.com/c/ODAyNTAzMTAxOTEy?cjc=4trqzz5i) |
| 📚 **Padrão GetX** | Documentação de referência do padrão utilizado. | [GetX Pattern](https://kauemurakami.github.io/getx_pattern/) |

---

## 📱 Aplicativos Publicados

* **Android:** [Download via Play Store](https://play.google.com/store/apps/details?id=br.uff.redescomunicacionais)
* **iOS (iPhone):** [Download via Apple Store](https://apps.apple.com/br/app/redes-comunicacionais-locais/id6759577931)

---

## 📐 Arquitetura Modular 

Esta arquitetura foi desenhada para ser altamente escalável, utilizando **GetX** para gestão de estado, navegação e injeção de dependências. O foco principal é a **separação de responsabilidades**.

### 📁 Estrutura de Pastas

```text
lib/
│
└── app/                         # Núcleo da aplicação
    │
    ├── data/                    # Camada de dados Global
    │   ├── providers/           # Chamadas diretas (API, Firebase, Hive)
    │   ├── repository/          # Abstração e tratamento de dados
    │   ├── services/            # Serviços globais (Auth, Conectividade)
    │   └── models/              # Modelos de dados globais
    │
    ├── modules/                 # Divisão por funcionalidades (Features)
    │   ├── internal/            # Módulos core (Splash, Login, Home)
            # Módulos de negócio (ex: Loja, Perfil)
    │       └── [nome_modulo]/
    │           ├── bindings/    # Injeção de dependências do módulo
    │           ├── controllers/ # Lógica de negócio e estado da UI
    │           ├── ui/          # Widgets e Páginas (View)
    │           ├── data/        # Dados exclusivos do módulo
    │           └── utils/       # Helpers específicos do módulo
    │
    ├── routes/                  # Gestão de Navegação
    │   ├── app_pages.dart       # Mapeamento Rota ↔ GetPage
    │   └── app_routes.dart      # Constantes de Strings das rotas
    │
    ├── utils/                   # Helpers Globais
                  # Extensões, validadores e constantes
    │
    └── main.dart                # Ponto de entrada do App