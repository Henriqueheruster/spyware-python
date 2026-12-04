# 🔐 Monitoramento de Teclado e Captura de Tela com Python

Projeto pessoal desenvolvido em Python com finalidade **didática e educacional**, explorando conceitos de monitoramento de eventos do teclado, captura de tela, manipulação de imagens, execução em segundo plano e comunicação via SMTP.

A aplicação foi desenvolvida para estudar, em ambiente controlado, algumas técnicas utilizadas em ferramentas de monitoramento e compreender seus possíveis impactos na segurança da informação.

## 🎯 Objetivo do Projeto

O objetivo é colocar em prática conceitos de programação Python relacionados a:

- Captura e tratamento de eventos do teclado.
- Identificação de teclas especiais e teclado numérico.
- Captura de tela utilizando Python.
- Captura de IP público
- Manipulação de imagens em memória.
- Envio de mensagens e anexos por e-mail.
- Execução de tarefas periódicas com `threading.Timer`.
- Utilização de bibliotecas externas para interação com o sistema operacional.

## ⚙️ Tecnologias e Bibliotecas

| Biblioteca | Finalidade |
|---|---|
| `pynput` | Estudo e captura de eventos do teclado. |
| `smtplib` | Comunicação com servidores SMTP. |
| `email.mime` | Construção de mensagens e anexos. |
| `threading` | Agendamento de tarefas periódicas. |
| `mss` | Captura de tela. |
| `Pillow` | Manipulação e conversão de imagens. |
| `io.BytesIO` | Manipulação de arquivos em memória. |
| `requests` | Comunicação com a internet. |

## 🧠 Funcionamento

O projeto foi dividido em algumas funcionalidades principais:

### 1. Captura de eventos do teclado

Utiliza a biblioteca `pynput` para estudar a identificação de eventos de teclado, incluindo:

- Letras e caracteres.
- Espaço, Enter e Tab.
- Backspace e Esc.
- Teclas modificadoras.
- Teclado numérico.

Também foi implementado um dicionário para realizar o tratamento dos códigos das teclas numéricas.

### 2. Captura de tela

A função `capturar_tela_bytes()` utiliza `mss` e `Pillow` para capturar uma imagem da tela e convertê-la em bytes, utilizando `BytesIO` para trabalhar diretamente em memória.

### 3. Comunicação SMTP

O projeto utiliza `smtplib` e as bibliotecas MIME para estudar a construção de mensagens de e-mail e o envio de conteúdo com anexos.

### 4. Agendamento de tarefas

A biblioteca `threading.Timer` foi utilizada para estudar a execução periódica de tarefas, trabalhando com intervalos de 60 segundos.

### 5. Execução com extensão PYW

O projeto utiliza a extensão `.pyw`, que no Windows permite executar scripts Python sem abrir a janela tradicional do terminal.

**Observação:** a ausência da janela do console não significa que o processo seja invisível ao sistema operacional. Ele continua podendo ser identificado pelo Gerenciador de Tarefas.

### 3. Captura de IP público

Utiliza a biblioteca `requests` para fazer comunicação com a API ipify : https://api.ipify.org
- Captura o IP público da maquina alvo e envia junto ao email

## 📚 Conhecimentos Aplicados

Durante o desenvolvimento, foram explorados conceitos importantes:

- Programação orientada a eventos.
- Funções e estruturas condicionais.
- Dicionários e manipulação de dados.
- Tratamento de exceções com `try/except`.
- Threads e temporizadores.
- Manipulação de arquivos e imagens em memória.
- Protocolos de comunicação.
- Bibliotecas de interação com o sistema operacional.

## ⚠️ Aviso de Segurança e Uso Responsável

Este projeto possui finalidade exclusivamente educacional e deve ser utilizado somente em computadores próprios ou em ambientes de laboratório com autorização explícita dos envolvidos.

A captura de informações digitadas e de imagens da tela pode envolver dados pessoais, credenciais e informações confidenciais.

**Não utilize este projeto para monitorar pessoas sem conhecimento e consentimento, coletar credenciais ou transmitir informações de terceiros.**

O objetivo é compreender conceitos técnicos relacionados à segurança da informação, estudar o funcionamento dessas ferramentas e desenvolver conhecimentos voltados à identificação e prevenção de ameaças.

## 👨‍💻 Autor

**Henrique Heruster**

*Projeto pessoal desenvolvido para fins de aprendizado, experimentação e estudos em segurança da informação.*
