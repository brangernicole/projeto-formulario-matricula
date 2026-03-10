# Estrelas do Amanhã — Formulário de Matrícula

Formulário de matrícula para a escola de educação infantil **Estrelas do Amanhã**. O projeto consiste em uma página web responsiva onde os responsáveis podem preencher os dados necessários para matricular seus filhos.

## 🎯 Objetivo

O objetivo deste projeto é criar uma interface de formulário de matrícula escolar, praticando conceitos de HTML e CSS como:

- Estruturação semântica de formulários com `fieldset` e `legend`
- Estilização de diferentes tipos de campos (inputs, selects, textareas, radio buttons, checkboxes e áreas de upload)
- Organização modular de estilos CSS
- Layout responsivo com Flexbox
- Uso de variáveis CSS para manter consistência visual

## 🖥️ Preview

O formulário contempla as seguintes seções:

- **Informações da criança** — nome completo, data de nascimento, sexo, informações médicas e upload da certidão de nascimento.
- **Endereço residencial** — CEP, rua, número, cidade e estado.
- **Informações do responsável** — nome, telefone e e-mail.
- **Opções de matrícula** — turno de estudo (manhã/tarde) e esporte (futebol, basquete, natação, yoga, vôlei, boxe).
- **Termos e condições** — aceite obrigatório antes do envio.

## 🛠️ Tecnologias

- HTML5
- CSS3
- Google Fonts (Poppins)

## 📁 Estrutura do Projeto

```
├── index.html
├── assets/
│   ├── icons/          # Ícones SVG do formulário
│   ├── Illustration.svg
│   ├── logo.svg
│   └── simbolo-estrela.svg
└── styles/
    ├── index.css       # Importa todos os estilos
    ├── global.css      # Reset e variáveis CSS
    ├── layout.css      # Layout geral da página
    ├── forms.css       # Estilos dos formulários
    └── fields/         # Estilos específicos por tipo de campo
        ├── buttons.css
        ├── checkbox.css
        ├── droparea.css
        ├── input.css
        └── radio.css
```

## 🚀 Como Usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/brangernicole/projeto-formulario-matricula.git
   ```
2. Abra o arquivo `index.html` no navegador.

