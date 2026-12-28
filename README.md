# VOLT Academia — Site Imersivo (modelo de portfólio)

Site de página única para a **VOLT Academia**, marca fictícia criada como site-modelo de portfólio de Eduardo Barbosa dos Santos. Preços, planos e textos são demonstrativos — não há academia, endereço ou canal de matrícula reais por trás desta página.

**Demo:** abra o `index.html` ou a página publicada via GitHub Pages deste repositório.

## O que o site tem

- Intro-assinatura automática que cai direto na home (sem botão, sem repetir estado)
- Hero com atleta sobre bloco de contraste da marca e tipografia gigante (palavra vazada + palavra na cor de destaque)
- Carrossel de modalidades com autoplay, setas, pontos e arrasto nativo no celular — clicar numa modalidade já a marca no configurador
- Grade densa de planos estilo PULSO (Mensal, Trimestral e Anual)
- **Monte seu plano**: configurador com preço ao vivo que mostra mensalidade e total do período separados; extras (personal, avaliação física, armário fixo) com seleção visual clara e opção de limpar o plano
- Matrícula pelo WhatsApp com a mensagem completa montada automaticamente (neste modelo, sem número: abre `wa.me/?text=` para escolher o contato; num cliente real, basta preencher a constante `WHATSAPP_NUMERO` no script)
- Marquee de benefícios em velocidade fixa, reto e centralizado, em CSS puro

## Técnica

- Um único `index.html` autossuficiente (HTML + CSS + JS inline, imagens e fontes embutidas): zero CDN, zero bibliotecas externas — o movimento é CSS puro e funciona mesmo com a rede externa fora do ar
- Paleta 60/30/10: grafite-azulado (60%), cinza-gelo (30%), amarelo-volt `#d8ff3d` (10%, só CTA, preço, seleção ativa e indicadores)
- Fontes locais: Space Grotesk (títulos), Archivo (texto), Space Mono (números/detalhes) e Newsreader itálica (contraste)
- Desktop (≥1024px) e celular com desenhos próprios; sem rolagem horizontal; carrosséis nunca prendem o scroll vertical

## Autor

Eduardo Barbosa dos Santos — [Portfólio](https://eduardo-barbosa-portfolio.pages.dev/) · [GitHub](https://github.com/DudssFnx) · [LinkedIn](https://www.linkedin.com/in/eduardobdev/)
