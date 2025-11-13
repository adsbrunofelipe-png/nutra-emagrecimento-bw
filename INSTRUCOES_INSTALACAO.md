# Instruções de Instalação - Site Index

## Descrição do Projeto

Este é um site VSL (Video Sales Letter) completo com:
- **Página de QUIZ**: Pergunta inicial com dois botões (Yes/No) que levam para a página de vídeo
- **Página de VÍDEO**: Exibe o vídeo com comentários, contador dinâmico de visualizações e footer
- **Rastreamento**: Google Pixel e UTMify integrados para rastreamento de conversões
- **Responsividade**: 100% responsivo para mobile, tablet e desktop

## Estrutura de Arquivos

```
site-index/
├── index.html                          # Arquivo principal (página de entrada)
├── assets/
│   ├── index-BdjorPyf.js              # JavaScript compilado
│   └── index-gBb9DTMl.css             # CSS compilado
└── .gitkeep                            # Arquivo de controle
```

## Como Instalar na Hospedagem

### Opção 1: Upload via FTP/SFTP (Recomendado)

1. **Extraia o arquivo `site-index.zip`** em seu computador
2. **Abra seu cliente FTP** (FileZilla, WinSCP, etc.)
3. **Conecte-se à sua hospedagem** com as credenciais fornecidas
4. **Navegue até a pasta raiz** (geralmente `public_html/` ou `www/`)
5. **Faça upload de todos os arquivos** mantendo a estrutura de pastas:
   - `index.html` → raiz
   - `assets/` → pasta assets na raiz

### Opção 2: Upload via Gerenciador de Arquivos (cPanel/Plesk)

1. **Extraia o arquivo `site-index.zip`** em seu computador
2. **Acesse o Gerenciador de Arquivos** da sua hospedagem
3. **Navegue até a pasta raiz** (geralmente `public_html/`)
4. **Clique em "Upload"** e selecione todos os arquivos
5. **Confirme o upload** e aguarde a conclusão

### Opção 3: Upload via Git (Para Hospedagens com Git)

```bash
# Clone ou crie um repositório
git init
git add .
git commit -m "Deploy site index"
git push origin main
```

## Configuração Importante

### Variáveis de Ambiente

O site usa as seguintes variáveis que podem ser configuradas:

- **VITE_APP_TITLE**: Título da página (padrão: "Página em Branco")
- **VITE_APP_LOGO**: URL do logo (padrão: vazio)

Se sua hospedagem suportar, você pode criar um arquivo `.env` na raiz com:

```
VITE_APP_TITLE=Seu Título Aqui
VITE_APP_LOGO=https://seu-dominio.com/logo.png
```

### Títulos das Abas

- **Página Quiz**: Título da aba = "QUIZ"
- **Página Vídeo**: Título da aba = "WATCH NOW"

## Funcionalidades

### Página de QUIZ (Rota: /)

- Pergunta: "This video contains Pink Salt hack for losing weight fast. Do you promise to watch the video in full?"
- Dois botões: "Yes" e "No"
- Ambos os botões levam para a página de vídeo
- Design minimalista e sofisticado

### Página de VÍDEO (Rota: /video)

- **Barra de aviso laranja**: Mostra número dinâmico de pessoas assistindo e data
- **Player de vídeo**: Integrado com Converteai (ID: 69153dcc3450e42c48bf34f5)
- **Seção de comentários**: Com replies aninhadas estilo Facebook
- **Footer**: Com links de privacidade, termos e disclaimer
- **Contador dinâmico**: Número de visualizações muda a cada carregamento (391-981)

## Rastreamento Integrado

O site possui duas tags de rastreamento instaladas:

### 1. Google Pixel
- **ID**: 691541b73e85b80456f38dd2
- **Função**: Rastrear conversões no Google Ads

### 2. UTMify
- **Função**: Capturar parâmetros UTM e rastrear origem do tráfego
- **Configurações**: Prevenção de XCOD, subids e suporte a CartPanda

## Teste de Funcionamento

Após fazer o upload, teste os seguintes pontos:

1. **Acesse o site**: Verifique se a página de QUIZ carrega corretamente
2. **Clique nos botões**: Ambos devem levar para a página de vídeo
3. **Verifique o vídeo**: O player deve carregar (pode levar alguns segundos)
4. **Teste em mobile**: Acesse pelo celular para verificar responsividade
5. **Verifique os títulos das abas**: Devem mudar de "QUIZ" para "WATCH NOW"

## Solução de Problemas

### O site não carrega

- Verifique se todos os arquivos foram enviados corretamente
- Certifique-se de que o arquivo `index.html` está na raiz
- Verifique se a pasta `assets/` está no mesmo nível que `index.html`

### O vídeo não aparece

- O player pode levar alguns segundos para carregar
- Verifique se sua hospedagem permite scripts externos (Converteai)
- Teste em outro navegador ou dispositivo

### Os estilos não aparecem corretamente

- Limpe o cache do navegador (Ctrl+Shift+Delete ou Cmd+Shift+Delete)
- Verifique se o arquivo CSS foi enviado corretamente
- Certifique-se de que os arquivos em `assets/` estão no lugar correto

### Rastreamento não funciona

- Verifique se os scripts de rastreamento estão carregando (abra o DevTools)
- Confirme que sua hospedagem permite scripts externos
- Teste os pixels no seu painel de Google Ads e UTMify

## Suporte Técnico

Se encontrar problemas:

1. Verifique o console do navegador (F12 → Console)
2. Procure por mensagens de erro
3. Verifique se todos os arquivos foram enviados
4. Teste em um navegador diferente

## Próximas Etapas Recomendadas

1. **Adicionar formulário de captura**: Implementar modal para coletar emails
2. **Integrar CRM**: Conectar com ferramentas como Zapier, Make, etc.
3. **Otimizar SEO**: Adicionar meta tags e schema markup
4. **Configurar analytics**: Integrar Google Analytics para medir performance
5. **Testar conversões**: Validar que os pixels estão acionando corretamente

---

**Data de Criação**: 12 de Novembro de 2025
**Versão**: 1.0
**Status**: Pronto para Produção
