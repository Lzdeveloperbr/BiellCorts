# Biiel Cort's — site da barbearia

Site one-page da **Biiel Cort's**, barbearia em Poloni-SP ([@biiell_cortees](https://www.instagram.com/biiell_cortees/)).
HTML, CSS e JavaScript puros: sem build, sem dependências para instalar.

## Configurar (único lugar que precisa editar)
No `index.html`, procure o bloco `CONFIG`:

```js
const CONFIG = {
  whatsapp: "5517900000000",   // 55 + DDD + número  ← TROCAR PELO REAL
  endereco: "",                // "Rua Tal, 123 — Centro, Poloni-SP"
  horarios: [],                // ["Seg a Sex · 9h às 20h", "Sábado · 8h às 18h"]
  precos: { "Corte & Fade": null, "Barba": null, ... } // ex.: 35
};
```
Campos vazios mostram textos neutros ("valor no WhatsApp", "endereço na confirmação").
Preenchidos, aparecem automaticamente nos serviços, no agendamento (com estimativa de valor),
no FAQ, no cartão de contato e no link do mapa.

## Seções
Preloader · Hero com slideshow · Marquee · Manifesto · Serviços · Galeria · O barbeiro ·
Números · A experiência · Agendamento interativo · Cuidados em casa · Dúvidas (FAQ) ·
Instagram · Contato · Rodapé · 404

## Recursos
- Agendamento: serviço(s) + dia + período + nome → abre o WhatsApp com a mensagem pronta
- Animações: GSAP + ScrollTrigger (CDN), parallax, galeria horizontal fixada (desktop),
  carrossel com swipe (celular), lightbox, contadores, cursor e botões magnéticos
- Funciona sem GSAP (fallback) e respeita `prefers-reduced-motion`
- SEO: meta tags, Open Graph (`assets/og.jpg`), dados estruturados `BarberShop` (JSON-LD)
- PWA: `manifest.webmanifest`, ícones e favicon
- Imagens WebP responsivas (640 e 1134 px) com JPG de fallback
- Acessibilidade: link "pular para o conteúdo", foco visível, alt text, contraste AA

## Fotos
Ficam em `assets/img/`. Para qualidade máxima, substitua pelos originais mantendo o nome
e gere as versões `.webp` e `-640.webp` (ou apague o `srcset` das tags `<img>`).

## Publicar no GitHub Pages
Settings → Pages → Deploy from a branch → `main` / root.
Depois, troque `assets/og.jpg` por URL absoluta nas meta tags `og:image` para a prévia no WhatsApp.
