# Estrutura do Projeto com GetX 📂

Este documento descreve a organização dos arquivos e pastas do projeto, seguindo o padrão da arquitetura **GetX**.

---

## Estrutura de Pastas
```plaintext
projeto/
├── lib/                      # Código principal do aplicativo.
│   ├── app/                  # Diretório principal do GetX.
│   │   ├── bindings/         # Configurações iniciais (dependências).
│   │   ├── controllers/      # Lógica e controle de estado.
│   │   ├── data/             # Modelos e serviços de dados.
│   │   │   ├── models/       # Modelos de dados.
│   │   │   ├── providers/    # Integração com APIs e Firebase.
│   │   ├── routes/           # Gerenciamento de rotas.
│   │   ├── ui/               # Interface do usuário (telas e widgets).
│   │   │   ├── pages/        # Telas organizadas por funcionalidade.
│   │   │   ├── widgets/      # Componentes reutilizáveis.
│   │   ├── utils/            # Utilitários e helpers.
├── assets/                   # Recursos estáticos (imagens, ícones, etc.).
├── test/                     # Testes automatizados.
