#!/bin/bash
# ================================================
# BOT IA SIMPLE CON GEMINI (GRATIS) - SOLO RESPONDER MENSAJES
# ================================================

set -e

# Colores
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
PURPLE='\033[0;35m'
NC='\033[0m'
BOLD='\033[1m'

clear
echo -e "${CYAN}${BOLD}"
cat << "BANNER"
╔══════════════════════════════════════════════════════════════╗
║                                                              ║
║      ██████╗  ██████╗ ████████╗    ██████╗ ██╗              ║
║     ██╔════╝ ██╔═══██╗╚══██╔══╝    ██╔══██╗██║              ║
║     ██║  ███╗██║   ██║   ██║       ██████╔╝██║              ║
║     ██║   ██║██║   ██║   ██║       ██╔══██╗██║              ║
║     ╚██████╔╝╚██████╔╝   ██║       ██████╔╝██║              ║
║      ╚═════╝  ╚═════╝    ╚═╝       ╚═════╝ ╚═╝              ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║          🤖 BOT IA - GEMINI (COMPLETAMENTE GRATIS)          ║
║               📱 WhatsApp + Google Gemini                   ║
║               💰 1500 mensajes diarios GRATIS               ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
BANNER
echo -e "${NC}"

echo -e "${GREEN}✅ CARACTERÍSTICAS:${NC}"
echo -e "  📱 ${CYAN}WhatsApp${NC} - Conexión con WPPConnect"
echo -e "  🤖 ${PURPLE}Google Gemini${NC} - IA GRATUITA de Google"
echo -e "  💾 ${YELLOW}SQLite${NC} - Historial de conversaciones"
echo -e "  🆓 ${GREEN}1500 mensajes/día${NC} - Completamente gratis"
echo -e "${CYAN}══════════════════════════════════════════════════════════════${NC}\n"

# Verificar root
if [[ $EUID -ne 0 ]]; then
    echo -e "${RED}❌ Debes ejecutar como root${NC}"
    exit 1
fi

read -p "$(echo -e "${YELLOW}¿Instalar bot IA con Gemini? (s/N): ${NC}")" -n 1 -r
echo
if [[ ! $REPLY =~ ^[Ss]$ ]]; then
    echo -e "${RED}❌ Cancelado${NC}"
    exit 0
fi

# ================================================
# SOLICITAR API KEY DE GEMINI
# ================================================
echo -e "\n${CYAN}🔑 Configuración de Gemini API${NC}"
echo -e "${YELLOW}⚠️  Necesitarás una API Key de Google Gemini${NC}"
echo -e "📝 Obtén tu API key gratis en: ${CYAN}https://aistudio.google.com/app/apikey${NC}"
echo -e "   (Es completamente gratis - 1500 requests por día)\n"

read -p "Ingresa tu API Key de Gemini: " GEMINI_API_KEY

# Opción para múltiples API keys (para aumentar límite)
echo -e "\n${YELLOW}💡 Para aumentar el límite diario, puedes usar múltiples API keys${NC}"
echo -e "   (Opcional - presiona Enter para omitir)"
read -p "API Key 2 (opcional): " GEMINI_API_KEY2
read -p "API Key 3 (opcional): " GEMINI_API_KEY3

# ================================================
# INSTALAR DEPENDENCIAS BÁSICAS
# ================================================
echo -e "\n${CYAN}📦 Instalando dependencias...${NC}"

apt-get update -y
apt-get install -y curl wget git sqlite3 nodejs npm

# Node.js 18.x
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt-get install -y nodejs

# Chrome (necesario para WPPConnect)
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list
apt-get update -y
apt-get install -y google-chrome-stable

echo -e "${GREEN}✅ Dependencias instaladas${NC}"

# ================================================
# PREPARAR ESTRUCTURA SIMPLE
# ================================================
echo -e "\n${CYAN}📁 Creando estructura...${NC}"

INSTALL_DIR="/opt/bot-ia-gemini"
DB_FILE="$INSTALL_DIR/data/conversations.db"

# Limpiar anterior
pm2 delete bot-gemini 2>/dev/null || true
rm -rf "$INSTALL_DIR" 2>/dev/null || true

# Crear directorios
mkdir -p "$INSTALL_DIR"/{data,sessions,logs}

# Construir array de API keys
API_KEYS="[\"$GEMINI_API_KEY\""
if [ ! -z "$GEMINI_API_KEY2" ]; then
    API_KEYS="$API_KEYS, \"$GEMINI_API_KEY2\""
fi
if [ ! -z "$GEMINI_API_KEY3" ]; then
    API_KEYS="$API_KEYS, \"$GEMINI_API_KEY3\""
fi
API_KEYS="$API_KEYS]"

# Crear configuración
cat > "$INSTALL_DIR/config.json" << EOF
{
    "gemini_api_keys": $API_KEYS,
    "model": "gemini-1.5-flash",
    "system_prompt": "Eres un asistente amigable que responde mensajes de WhatsApp de forma clara y concisa. Responde en el mismo idioma en que te escriben.",
    "database": "$DB_FILE",
    "max_tokens": 300,
    "temperature": 0.7
}
EOF

# Crear base de datos simple
sqlite3 "$DB_FILE" << 'SQL'
CREATE TABLE conversations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    phone TEXT,
    message TEXT,
    response TEXT,
    model_used TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_conversations_phone ON conversations(phone);
SQL

echo -e "${GREEN}✅ Estructura creada${NC}"

# ================================================
# CREAR BOT CON GEMINI
# ================================================
echo -e "\n${CYAN}🤖 Creando bot con Gemini IA...${NC}"

cd "$INSTALL_DIR"

# package.json
cat > package.json << 'EOF'
{
    "name": "bot-ia-gemini",
    "version": "1.0.0",
    "main": "bot.js",
    "dependencies": {
        "@wppconnect-team/wppconnect": "^1.24.0",
        "qrcode-terminal": "^0.12.0",
        "sqlite3": "^5.1.7",
        "@google/generative-ai": "^0.1.3",
        "chalk": "^4.1.2"
    }
}
EOF

echo -e "${YELLOW}📦 Instalando dependencias...${NC}"
npm install

# Crear bot.js con Gemini
cat > bot.js << 'EOF'
const wppconnect = require('@wppconnect-team/wppconnect');
const qrcode = require('qrcode-terminal');
const sqlite3 = require('sqlite3').verbose();
const { GoogleGenerativeAI } = require('@google/generative-ai');
const fs = require('fs');
const chalk = require('chalk');
const path = require('path');

// Cargar configuración
const config = JSON.parse(fs.readFileSync('./config.json', 'utf8'));

// Configurar múltiples API keys para balanceo de carga
let currentKeyIndex = 0;
const genAIList = config.gemini_api_keys.map(key => new GoogleGenerativeAI(key));

// Inicializar base de datos
const db = new sqlite3.Database(config.database);

console.log(chalk.cyan.bold('\n🤖 Iniciando Bot IA con Gemini...'));
console.log(chalk.yellow(`📊 API Keys configuradas: ${genAIList.length}`));
console.log(chalk.green(`💰 Límite diario estimado: ${1500 * genAIList.length} mensajes\n`));

// Función para obtener respuesta de Gemini con rotación de keys
async function getGeminiResponse(message) {
    let attempts = 0;
    const maxAttempts = genAIList.length * 2; // Intentar cada key hasta 2 veces
    
    while (attempts < maxAttempts) {
        try {
            const currentKeyIndex = attempts % genAIList.length;
            const genAI = genAIList[currentKeyIndex];
            
            // Obtener el modelo
            const model = genAI.getGenerativeModel({ 
                model: config.model || "gemini-1.5-flash",
                generationConfig: {
                    maxOutputTokens: config.max_tokens || 300,
                    temperature: config.temperature || 0.7
                }
            });
            
            // Crear prompt con contexto
            const prompt = `${config.system_prompt}\n\nUsuario: ${message}\nAsistente:`;
            
            // Generar respuesta
            const result = await model.generateContent(prompt);
            const response = await result.response;
            const text = response.text();
            
            // Registrar qué key se usó
            console.log(chalk.green(`✅ Respuesta generada con API key ${currentKeyIndex + 1}`));
            
            return {
                text: text,
                keyUsed: currentKeyIndex
            };
            
        } catch (error) {
            console.log(chalk.yellow(`⚠️ Error con key ${(attempts % genAIList.length) + 1}: ${error.message}`));
            attempts++;
            
            if (attempts >= maxAttempts) {
                throw new Error('Todas las API keys fallaron');
            }
            
            // Pequeña pausa antes de reintentar
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
    }
}

// Guardar conversación
function saveConversation(phone, message, response, modelUsed) {
    db.run(
        'INSERT INTO conversations (phone, message, response, model_used) VALUES (?, ?, ?, ?)',
        [phone, message, response, modelUsed]
    );
}

// Mostrar estadísticas cada hora
setInterval(() => {
    db.get('SELECT COUNT(*) as total FROM conversations WHERE timestamp > datetime("now", "-1 hour")', [], (err, row) => {
        if (!err && row) {
            console.log(chalk.cyan(`📊 Estadísticas: ${row.total} mensajes en la última hora`));
        }
    });
}, 3600000); // Cada hora

// Iniciar cliente de WhatsApp
console.log(chalk.yellow('📱 Esperando escaneo de QR...\n'));

wppconnect.create({
    session: 'bot-gemini',
    statusFind: (status, session) => {
        console.log(chalk.cyan('📡 Estado:'), status);
        if (status === 'notLogged') {
            console.log(chalk.yellow('📲 Escanea el QR para conectar...'));
        }
    },
    qrCallBack: (qrCode) => {
        console.log(chalk.purple('\n📱 ESCANEA ESTE QR CON WHATSAPP:\n'));
        qrcode.generate(qrCode, { small: true });
        console.log(chalk.cyan('\n🔄 El QR se actualizará automáticamente si expira\n'));
    },
    headless: true,
    devtools: false,
    useChrome: true,
    debug: false,
    logLevel: 'error',
    createPathFileToken: true,
    waitForLogin: true,
    autoClose: 60000
}).then(client => {
    console.log(chalk.green.bold('\n✅ ¡Bot conectado a WhatsApp!'));
    console.log(chalk.green(`🤖 Escuchando mensajes con ${config.model}...\n`));
    
    client.onMessage(async (message) => {
        // Solo responder mensajes de texto (no grupos, no comandos)
        if (message.isGroupMsg === false && message.type === 'chat') {
            const senderName = message.sender.pushname || message.sender.verifiedName || 'Usuario';
            console.log(chalk.blue(`📨 Mensaje de ${senderName}: ${message.body}`));
            
            try {
                // Mostrar indicador de escritura
                await client.startTyping(message.from);
                
                // Obtener respuesta de Gemini
                const { text: response, keyUsed } = await getGeminiResponse(message.body);
                
                // Detener indicador de escritura
                await client.stopTyping(message.from);
                
                // Enviar respuesta
                await client.sendText(message.from, response);
                
                // Guardar en historial
                saveConversation(message.from, message.body, response, `key_${keyUsed + 1}`);
                
                console.log(chalk.green(`✅ Respondido a ${senderName} usando API key ${keyUsed + 1}`));
                
            } catch (error) {
                console.log(chalk.red('❌ Error:', error.message));
                await client.sendText(message.from, "Lo siento, tuve un problema técnico. Por favor intenta de nuevo en unos momentos. 😅");
            }
        }
    });
    
    // Manejar desconexiones
    client.onStateChange((state) => {
        console.log(chalk.yellow('📡 Estado cambiado:'), state);
        if (state === 'DISCONNECTED' || state === 'UNPAIRED') {
            console.log(chalk.red('❌ Desconectado. Reconectando...'));
        }
    });
    
}).catch(error => {
    console.error(chalk.red('❌ Error fatal:'), error);
    process.exit(1);
});

// Manejar cierre graceful
process.on('SIGINT', () => {
    console.log(chalk.yellow('\n👋 Cerrando bot...'));
    db.close();
    process.exit(0);
});
EOF

echo -e "${GREEN}✅ Bot creado exitosamente${NC}"

# ================================================
# INICIAR BOT CON PM2
# ================================================
echo -e "\n${CYAN}🚀 Iniciando bot con PM2...${NC}"

# Instalar PM2 si no existe
npm install -g pm2

# Iniciar bot
cd "$INSTALL_DIR"
pm2 start bot.js --name bot-gemini
pm2 save
pm2 startup

# Configurar rotación de logs
pm2 install pm2-logrotate

echo -e "\n${GREEN}✅ BOT INSTALADO CON GEMINI (GRATIS)${NC}"
echo -e "${CYAN}══════════════════════════════════════════════════════════════${NC}"
echo -e "📱 ${YELLOW}Escanea el QR que aparecerá arriba${NC}"
echo -e "🤖 ${GREEN}Modelo:${NC} Gemini 1.5 Flash"
echo -e "💰 ${PURPLE}Límite diario:${NC} ${1500 * [1,2,3]} mensajes"
echo -e "${CYAN}══════════════════════════════════════════════════════════════${NC}"
echo -e "📝 Comandos útiles:"
echo -e "   ${YELLOW}Ver logs:${NC} pm2 logs bot-gemini"
echo -e "   ${YELLOW}Reiniciar:${NC} pm2 restart bot-gemini"
echo -e "   ${YELLOW}Detener:${NC} pm2 stop bot-gemini"
echo -e "   ${YELLOW}Monitorear:${NC} pm2 monit"
echo -e "${CYAN}══════════════════════════════════════════════════════════════${NC}"
echo -e "📊 ${GREEN}Para ver estadísticas:${NC}"
echo -e "   sqlite3 $DB_FILE 'SELECT COUNT(*) FROM conversations;'"
echo -e "${CYAN}══════════════════════════════════════════════════════════════${NC}"
