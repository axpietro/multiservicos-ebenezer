<div align="center">

# Pró Hidráulica Ebenezer

Landing page para bombeiro hidráulico, caça vazamentos e desentupidora 24h em BH, Betim e Contagem.

**[Ver o site no ar](https://multiservicosebenezer.com.br/)**

<img src="img/desktop.webp" width="73%" alt="Versão desktop do site Pró Hidráulica Ebenezer">
<img src="img/mobile.webp" width="23%" alt="Versão mobile do site Pró Hidráulica Ebenezer">

</div>

## Destaques

- **Conversão:** WhatsApp e ligação direta no topo, no conteúdo e fixos na tela
- **Mensuração:** Google Tag Manager instalado, com `dataLayer`
- **Responsivo:** imagens e layout adaptados para desktop e celular
- **SEO local:** meta tags, URL canônica, sitemap, robots e dados estruturados (`Plumber`)
- **Performance:** imagens AVIF/WebP responsivas, fontes WOFF2, pré-carregamento e carregamento sob demanda
- **Servidor:** HTTPS sem `www`, compressão, cache longo e cabeçalhos de segurança
- **Páginas legais:** política de privacidade e termos de uso

## Stack

React · TanStack · Tailwind CSS · páginas pré-renderizadas · Apache (`.htaccess`) na HostGator

## Sobre este repositório

Contém a **versão compilada** (build de produção), pronta para hospedagem, e não o código-fonte.

```
index.html               página principal
politica-de-privacidade/ política de privacidade
termos-de-uso/           termos de uso
assets/                  JavaScript, CSS e outros arquivos gerados
images/, fonts/          imagens e fontes
.htaccess                redirecionamentos, compressão, cache e cabeçalhos
```

Para rodar localmente:

```bash
python3 -m http.server 8000
```
