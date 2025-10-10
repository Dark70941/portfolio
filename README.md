# 🚀 Portfólio Pedro Henrique - Desenvolvedor Full Stack

Portfólio profissional desenvolvido para showcasing de projetos e habilidades em desenvolvimento web.

## 👨‍💻 Sobre o Desenvolvedor

**Pedro Henrique** - 18 anos, desenvolvedor Full Stack com 4 anos de experiência em:
- Automação e Inteligência Artificial
- Soluções Web (E-commerce, Landing Pages)
- Freelances e Projetos Acadêmicos

## 🎯 Projetos em Destaque

### 1. **E-commerce de Periféricos e Peças** 
*Projeto Acadêmico*
- **Tecnologias:** ASP.NET Core 9.0, C#, Entity Framework, SQLite
- **Funcionalidades:** Sistema completo de e-commerce com pagamento Mercado Pago
- **Diferenciais:** 
  - Arquitetura MVC completa com Repository Pattern
  - Sistema de autenticação dupla (clientes + funcionários)
  - Integração completa Mercado Pago (cartão, PIX, boleto)
  - Painel administrativo funcional
  - Sistema de cupons e promoções
  - API REST com Swagger

### 2. **Lava Rápido Express**
*Freelance - Landing Page*
- **Tecnologias:** HTML5, CSS3, JavaScript puro
- **Funcionalidades:** Landing page responsiva para empresa de lava rápido
- **Diferenciais:**
  - Design mobile-first totalmente responsivo
  - Integração WhatsApp para conversão
  - SEO otimizado com meta tags
  - Performance otimizada (CSS/JS puros)
  - Google Maps integrado

### 3. **Venda de Objetos Feitos por Impressora 3D**
*Freelance - Landing Page E-commerce*
- **Tecnologias:** HTML5, CSS3, JavaScript, .htaccess
- **Funcionalidades:** Site para venda de objetos 3D (animes, carros, dragões)
- **Diferenciais:**
  - Galeria interativa com modal responsivo
  - Sistema de 8 cores para personalização
  - Medidas de segurança avançadas (proteção de conteúdo)
  - Lazy loading e compressão GZIP
  - Proteção contra hotlinking

## 🛠️ Tecnologias Utilizadas no Portfólio

### Frontend
- **HTML5** - Estrutura semântica moderna
- **CSS3** - Design responsivo com CSS Grid/Flexbox
- **JavaScript ES6+** - Interatividade e animações
- **Font Awesome 6** - Sistema de ícones
- **Google Fonts** - Tipografia (Inter)

### Funcionalidades
- ✅ Design responsivo (mobile-first)
- ✅ Sistema de abas para projetos
- ✅ Modal interativo para imagens
- ✅ Animações CSS e JavaScript
- ✅ Formulário de contato funcional
- ✅ Navegação suave entre seções
- ✅ Header fixo com efeito scroll
- ✅ Otimizado para SEO

## 🚀 Como Hospedar no GitHub Pages

### 1. Preparação do Repositório
```bash
# 1. Criar repositório no GitHub
# Nome sugerido: portfolio ou seu-nome.github.io

# 2. Clonar localmente
git clone https://github.com/SEU_USUARIO/portfolio.git
cd portfolio

# 3. Copiar arquivos do portfólio
# Copie todos os arquivos desta pasta para o repositório clonado
```
### 2. Configuração das Imagens
```bash
# Criar pasta images e adicionar suas imagens
mkdir images

# Adicionar as imagens dos projetos:
# - ecommerce-home.jpg (tela inicial do e-commerce)
# - ecommerce-login.jpg (tela de login do e-commerce)  
# - ecommerce-admin.jpg (painel administrativo do e-commerce)
# - lavarapido-sobre.jpg (seção sobre do Lava Rápido)
# - marcel3d-trabalhos.jpg (galeria de trabalhos de impressão 3D)
# - marcel3d-cores.jpg (sistema de cores para impressão 3D)
```bash
# 1. Adicionar arquivos ao git
git add .
git commit -m "Adicionar portfólio completo"
git push origin main

# 2. Configurar GitHub Pages
# - Vá para Settings > Pages no seu repositório
# - Source: Deploy from a branch
# - Branch: main / (root)
# - Clique em Save
```

### 4. Personalização Necessária
Antes do deploy, personalize os seguintes dados no `index.html`:

```html
<!-- Suas informações pessoais -->
<title>SEU_NOME - Desenvolvedor Full Stack</title>

<!-- Links dos projetos -->
<a href="LINK_GITHUB_KABOOM" class="btn btn-primary">Ver Código</a>
<a href="LINK_DEMO_KABOOM" class="btn btn-secondary">Demo Online</a>

<!-- Informações de contato -->
<p>seu.email@email.com</p>
<p>linkedin.com/in/seu-perfil</p>
<p>github.com/seu-usuario</p>
<p>(XX) XXXXX-XXXX</p>
```

## 📁 Estrutura do Projeto

```
portfolio/
├── index.html          # Página principal
├── styles.css          # Estilos responsivos
├── script.js           # Funcionalidades JavaScript
├── README.md           # Documentação
└── images/             # Imagens dos projetos
    ├── ecommerce-home.jpg
    ├── ecommerce-login.jpg
    ├── ecommerce-admin.jpg
    ├── lavarapido-sobre.jpg
    ├── marcel3d-trabalhos.jpg
    └── marcel3d-cores.jpg
```

## 🎨 Customização

### Cores do Tema
Edite as variáveis CSS em `styles.css`:
```css
:root {
    --primary-color: #667eea;    /* Cor principal */
    --secondary-color: #764ba2;  /* Cor secundária */
    --accent-color: #ffc107;     /* Cor de destaque */
}
```

### Adicionar Novos Projetos
1. Adicione uma nova aba em `.projetos-tabs`
2. Crie o conteúdo em `.tab-content`
3. Adicione as imagens na pasta `images/`
4. Atualize o JavaScript se necessário

## 📱 Responsividade

O portfólio é totalmente responsivo com breakpoints:
- **Mobile**: < 768px (layout em coluna única)
- **Tablet**: 768px - 1024px (layout adaptativo)
- **Desktop**: > 1024px (layout completo)

## 🔧 Manutenção

### Atualizações Regulares
- Adicionar novos projetos conforme desenvolvidos
- Atualizar tecnologias e habilidades
- Manter informações de contato atualizadas
- Otimizar imagens para melhor performance

### Performance
- Imagens otimizadas (WebP quando possível)
- CSS e JavaScript minificados para produção
- Lazy loading implementado
- Cache otimizado

## 📊 Analytics (Opcional)

Para rastrear visitantes, adicione Google Analytics:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🌐 SEO

O portfólio já inclui:
- ✅ Meta tags otimizadas
- ✅ Estrutura semântica HTML5
- ✅ Alt text em imagens
- ✅ Schema markup (pode ser expandido)
- ✅ URLs amigáveis
- ✅ Sitemap.xml (criar se necessário)

## 📞 Suporte

Para dúvidas sobre implementação ou customização:
- **Email:** pedro.dev@email.com
- **LinkedIn:** linkedin.com/in/pedro-henrique-dev
- **GitHub:** github.com/pedro-henrique-dev

---

## 🎉 Resultado Final

Após o deploy, seu portfólio estará disponível em:
- `https://SEU_USUARIO.github.io/portfolio/` (se o repo se chama portfolio)
- `https://SEU_USUARIO.github.io/` (se o repo se chama SEU_USUARIO.github.io)

**Características do portfólio:**
- ✅ Design profissional e moderno
- ✅ Totalmente responsivo
- ✅ Carregamento rápido
- ✅ SEO otimizado
- ✅ Fácil manutenção
- ✅ Pronto para GitHub Pages

**Tempo estimado de deploy:** 5-10 minutos após push para GitHub

---

*Desenvolvido por Pedro Henrique - Transformando ideias em soluções digitais! 🚀*
