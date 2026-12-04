# 🎬 The Animation Database (TADB)

Site de banco de dados de animações, que permite **buscar e consultar informações sobre filmes animados** de forma rápida.

🔗 **Acesse o projeto:** [The Animation Database](https://hiagoernesto.github.io/The-Animation-Database/)

![Prévia do The Animation Database](screenshot.png)

## 📌 Sobre o projeto

O **TADB** reúne filmes de animação em um catálogo com cards. Cada card mostra o **pôster**, o **título com o ano de lançamento** e uma **sinopse**, e o usuário pode procurar pelo nome ou pela descrição.

Projeto desenvolvido durante o curso **"Imersão Dev com Google Gemini – 10ª Edição"**, da **Alura**.

## ✨ Funcionalidades

- **Busca** por título ou descrição, com campo no topo da página
- **Catálogo em cards** com pôster, título, ano e sinopse
- **Dados organizados em arquivo JSON** (`data.json`), separados da estrutura da página
- **Carregamento dinâmico** dos cards com JavaScript
- **Identidade visual própria**, com logo em SVG e tema escuro com destaques em vermelho e laranja
- **Layout responsivo** (confirme se funciona bem no celular)

## 🛠️ Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura da página |
| **CSS3** | Estilização e layout dos cards |
| **JavaScript** | Busca e renderização dos filmes |
| **JSON** | Armazenamento dos dados das animações |
| **GitHub Pages** | Hospedagem e deploy |

## 📁 Estrutura do projeto

```
The-Animation-Database/
├── data.json      # Dados dos filmes de animação
├── index.html     # Estrutura principal do site
├── logo.svg       # Logo do TADB
├── script.js      # Busca e criação dos cards
└── style.css      # Estilos do site
```

## ▶️ Como executar localmente

```bash
# 1. Clone o repositório
git clone https://github.com/hiagoernesto/The-Animation-Database.git

# 2. Acesse a pasta
cd The-Animation-Database

# 3. Abra o index.html no navegador
```

> ⚠️ Como o site lê o arquivo `data.json`, alguns navegadores bloqueiam esse carregamento ao abrir o `index.html` direto. Se isso acontecer, use a extensão **Live Server** do VS Code.

## 🎯 O que aprendi / pratiquei

- Consumo de dados em **JSON** com JavaScript
- Criação de elementos na página de forma dinâmica
- Implementação de um **campo de busca** com filtro
- Organização de um projeto em arquivos separados (HTML, CSS, JS e dados)
- Uso de IA como apoio no desenvolvimento, com o **Google Gemini**
- Publicação de um projeto com o **GitHub Pages**

## 🔮 Próximas melhorias

- [ ] Adicionar filtros por ano, estúdio ou gênero
- [ ] Criar página de detalhes para cada filme
- [ ] Incluir mais animações no banco de dados
- [ ] Melhorar acessibilidade e responsividade

## 👨‍💻 Autor

**Hiago Ernesto**, Front-End Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hiagoernesto)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hiagoernesto)
