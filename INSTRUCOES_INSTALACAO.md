# Instruções de Instalação - Espaço J Web App

## 📱 Como Instalar o App no Android

O HTML foi transformado em um **Progressive Web App (PWA)** instalável. Siga estas instruções:

### Método 1: Servidor Web Local (Recomendado)

1. **Instale um servidor web simples no seu computador:**
   - **Python**: Se você tem Python instalado, abra o terminal na pasta do arquivo e execute:
     ```bash
     python -m http.server 8000
     ```
   - **Node.js**: Se você tem Node.js, instale o `http-server`:
     ```bash
     npm install -g http-server
     http-server -p 8000
     ```
   - **Outras opções**: XAMPP, WAMP, ou qualquer servidor web local

2. **Acesse o app no seu celular Android:**
   - Certifique-se de que seu celular e computador estão na mesma rede Wi-Fi
   - No celular, abra o navegador Chrome
   - Digite o IP do seu computador seguido de `:8000`
     - Exemplo: `http://192.168.1.100:8000/EspacoJ_Standalone.html`
   - Você pode descobrir o IP do seu computador executando:
     - **Windows**: `ipconfig` (procure por "IPv4")
     - **Linux/Mac**: `ifconfig` ou `ip addr`

3. **Instale o app:**
   - Quando a página carregar, aparecerá um botão "Instalar App" no menu
   - Clique no botão e confirme a instalação
   - O app será instalado na tela inicial do seu Android

### Método 2: Hospedagem Online

1. **Faça upload do arquivo HTML para um serviço de hospedagem:**
   - GitHub Pages (gratuito)
   - Netlify (gratuito)
   - Vercel (gratuito)
   - Qualquer servidor web com HTTPS

2. **Acesse o link no seu celular Android**

3. **Instale o app usando o botão "Instalar App"**

### Método 3: Usando Apps de Servidor no Android

1. **Instale um app servidor no seu Android:**
   - **KSWEB** (servidor web completo)
   - **Simple HTTP Server** (servidor simples)
   - **HTTP Server** (várias opções na Play Store)

2. **Configure o servidor para servir o arquivo HTML**

3. **Acesse `http://localhost:porta/EspacoJ_Standalone.html` no Chrome**

4. **Instale o app usando o botão "Instalar App"**

## ⚠️ Importante

- **O app precisa ser acessado via HTTP/HTTPS** para funcionar como PWA instalável
- Abrir o arquivo diretamente do gerenciador de arquivos (`file://`) **não permite instalação**
- O Service Worker só funciona em conexões HTTP/HTTPS (não funciona em `file://`)

## ✅ Funcionalidades do PWA

- ✅ **Instalável**: Pode ser instalado como app nativo
- ✅ **Offline**: Funciona sem internet após primeira carga
- ✅ **Ícone na tela inicial**: Aparece como app normal
- ✅ **Modo standalone**: Abre sem barra do navegador
- ✅ **Cache inteligente**: Recursos são armazenados localmente

## 🔧 Solução de Problemas

### O botão "Instalar App" não aparece
- Certifique-se de que está acessando via HTTP/HTTPS (não `file://`)
- Verifique se o navegador suporta PWA (Chrome recomendado)
- Tente em modo anônimo para descartar cache

### O app não instala
- Verifique se o navegador tem permissão para instalar apps
- Alguns navegadores podem bloquear instalação em HTTP (preferem HTTPS)
- Tente usar HTTPS se possível

### Service Worker não funciona
- Service Workers não funcionam em `file://`
- Use um servidor web (HTTP/HTTPS)
- Verifique o console do navegador para erros

## 📝 Notas Técnicas

- O manifest e service worker são criados dinamicamente via JavaScript
- Tudo está embutido no HTML (standalone)
- Ícones são gerados via SVG embutido
- Funciona offline após primeira carga

