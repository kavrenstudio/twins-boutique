<p align="center"><img src="assets/cover.jpg" alt="TWINS Boutique — e-commerce" width="100%"></p>

# TWINS Boutique
> A luxury fashion e-commerce experience for a women's boutique in Manavgat, Antalya.

**Status:** Live — [twinsbutikshop.com](https://twinsbutikshop.com)  ·  **Category:** E-commerce  ·  **Year:** 2026  ·  **Role:** Brand experience, design & development

## The challenge
A physical boutique with a loyal local clientele needed an online store that feels as premium as the shop itself — fast on mobile, available in tourist languages, and connected to the store's real stock.

## The solution
- Cinematic brand intro and scroll-driven storytelling on the home page
- Collection, product and colour/size selection with per-colour imagery
- Cart, checkout and secure online card payment through a licensed payment provider
- Order tracking for customers
- Turkish, English and German versions
- Product catalogue fed by the store's own management system (see TWINS Retail Management System)
- Security headers, content security policy and CDN delivery

## Architecture (overview)
```mermaid
flowchart LR
  C[Customer] --> CDN[CDN] --> S[Multilingual storefront]
  S --> P[Payment provider]
  S --> O[Order service]
  O --> M[TWINS Retail Management System]
  M --> S
```
<sub>Overview only. Source code is proprietary.</sub>

## Technology
`HTML` · `CSS` · `JavaScript` · `PHP` · `SQL` · `Cloudflare` · `Canvas animation`

## Türkçe özet
Manavgat'taki kadın giyim butiği için lüks e-ticaret sitesi: sinematik giriş, renk/beden seçimi, güvenli kartlı ödeme, sipariş takibi, üç dil. Ürünler mağazanın kendi yönetim sisteminden gelir.

---
<sub>© KAVREN — Proprietary project. Source code is not published.</sub>
