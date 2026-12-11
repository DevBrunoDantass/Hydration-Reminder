# 💧 Hydration Reminder

Aplicativo desktop leve e minimalista desenvolvido em **Python** para lembrar você de beber água ao longo do dia, rodando em segundo plano na bandeja do sistema (System Tray).

![Preview do Hydration Reminder](assets/preview.png)

## ✨ Funcionalidades

- **Lembretes periódicos configuráveis:** escolha intervalos de `1`, `15`, `30`, `45`, `60` ou `90` minutos.
- **Pop-up discreto no canto da tela:** janela *always-on-top* com opção de registrar o consumo na hora ou adiar por 10 minutos.
- **Contador diário com reset automático:** acompanha quantos copos foram consumidos no dia e zera automaticamente à meia-noite.
- **Execução em segundo plano (System Tray):** ao fechar a janela principal, o app continua ativo na bandeja do Windows sem ocupar espaço na barra de tarefas.
- **Persistência local segura:** salva configurações e progresso diário em JSON com escrita atômica.

## 🛠️ Tecnologias e Decisões Técnicas

- **Python 3.10+**
- **Tkinter:** interface gráfica nativa em modo escuro (*Dark Mode*) com área rolável adaptável.
- **Pillow (PIL):** redimensionamento proporcional da imagem e geração dinâmica de ícone *fallback* caso o arquivo `agua.png` não seja encontrado.
- **pystray:** integração com a bandeja do sistema operacional.
- **Arquitetura Thread-Safe:** o loop do `pystray` roda em uma `threading.Thread` separada e comunica-se com a interface `Tkinter` exclusivamente via `queue.Queue` e `janela.after()`.
- **Escrita Atômica:** os dados são gravados primeiro em `.tmp` e movidos com `Path.replace()` para evitar corrupção do arquivo `hidratacao.json`.

## 🚀 Como executar o projeto

### 1. Clone o repositório
```bash
git clone [https://github.com/SEU-USUARIO/hydration-reminder.git](https://github.com/SEU-USUARIO/hydration-reminder.git)
cd hydration-reminder
