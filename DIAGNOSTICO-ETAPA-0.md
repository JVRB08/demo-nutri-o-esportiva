# DIAGNÓSTICO COMPLETO — ETAPA 0 (AUDITORIA E SEGURANÇA)

Projeto: Marina Albuquerque — Nutrição Esportiva (https://www.jvbessa.com.br/)
Status: Nenhuma alteração foi feita no código do site. Nenhum commit, push ou deploy foi realizado.
Plano salvo em: PLANO-V2.md (raiz do projeto).

--------------------------------------------------
1. ESTADO DO GIT E CHECKPOINT LOCAL
--------------------------------------------------
- Branch: main (sincronizada com origin/main no commit 938e1f0).
- Código do site sem modificações pendentes.
- Checkpoint local não destrutivo salvo em scratch/checkpoint-etapa0/ (cópias de public/index2.html, src/pages/index.astro, astro.config.mjs e package.json).

--------------------------------------------------
2. ESTRUTURA DO PROJETO E ARQUIVOS POR SEÇÃO
--------------------------------------------------
- Rota principal (/): src/pages/index.astro lê integralmente public/index2.html (9.790 linhas, 325,6 KB).
- public/index2.html concentra todo o HTML, CSS (1 bloco <style>) e JS (3 scripts inline + public/js/gsap.min.js e ScrollTrigger.min.js).
- Arquivos legados em src/assets/ (não servidos na rota /, mas presentes no repositório):
  - src/assets/index.html (28,7 KB): contém "CRN-11 00000".
  - src/assets/index3.html (49,1 KB): contém "CRN Verificado", "5.0 de avaliação", "Transformações Reais", "Especialista em Emagrecimento".
- Seções em public/index2.html:
  1. Header & Menu Mobile (#mobHeader, #mobMenu)
  2. Hero Cinematográfica (#hero)
  3. Para quem é + Carrossel + Unboxing Caneta + Frase final (#resultados, #painCarousel, #penBlock)
  4. Marquee (#marqueeSection)
  5. Sobre a Marina + Como é o acompanhamento (#sobre, #como-funciona)
  6. Depoimentos (#depoimentos)
  7. Planos (#planos)
  8. Dúvidas Frequentes (#faq)
  9. Formulário em 3 passos (#fale-com-a-marina, #leadForm)
  10. Contato & Mapa (#contato, #contactMap)
  11. Rodapé + Modal Privacidade + Botões Flutuantes + Tela QR do PC (#rodape, #privacyModal, #mobFabStack, .pc-mobile-gate)

--------------------------------------------------
3. INTEGRAÇÕES, EVENTOS E FORMULÁRIO
--------------------------------------------------
- Google Tag Manager: GTM-M7DLNQ4S instalado no <head>.
- Google Analytics 4 (via GTM + gtag/dataLayer):
  - click_agendar_whatsapp_hero (#btnHeroWhatsapp)
  - click_quero_ritmo (#btnQueroRitmo)
  - generate_lead (no envio do #leadForm demonstrativo)
- Meta Pixel (ID 896914809141874):
  - PageView no <head> + <noscript>
  - Contact (evento padrão) + 8 eventos personalizados (WhatsApp_Hero, WhatsApp_Menu, WhatsApp_Plano_Largada, WhatsApp_Plano_Ritmo, WhatsApp_Plano_Temporada, WhatsApp_Contato, WhatsApp_Rodape, WhatsApp_Flutuante) em cliques nos links wa.me
  - Lead (evento padrão) ao enviar #leadForm demonstrativo
- Google Sheets / Apps Script:
  - Constante APPS_SCRIPT_URL = '' (vazia no código atual).
  - Não envia dados reais hoje porque está vazia, mas não possui trava explícita de ambiente público nem aviso prévio para o usuário usar dados fictícios.
- Serviços externos carregados:
  - Google Fonts (DM Sans, Playfair Display, Great Vibes, JetBrains Mono)
  - Google Tag Manager / GA4
  - Meta Pixel (connect.facebook.net)
  - Google Maps embed (iframe do BS Design)
  - 1 imagem externa do Unsplash (dentro de .results__desktop, oculto no mobile)
- Links externos fictícios:
  - Múltiplos links para wa.me/5585900000000 e instagram.com/exemplo.nutri.

--------------------------------------------------
4. PROBLEMAS ENCONTRADOS (CREDIBILIDADE, PRIVACIDADE E CÓDIGO OCULTO)
--------------------------------------------------
- Política de Privacidade divergente da realidade (public/index2.html, linha 8447):
  Afirma que "não coleta nem armazena dados pessoais em formulários internos", mas a página possui #leadForm (Nome + WhatsApp) além de GTM, GA4, Meta Pixel, Google Fonts e Google Maps.
- Credenciais e selos fictícios visíveis no mobile:
  - "CRN-6 00000" (linhas 7645 e 8394)
  - "Avaliação 5 de 5 estrelas" nos 3 depoimentos (linhas 7801, 7824, 7847)
- Credenciais e selos fictícios ocultos no HTML (blocos desktop não exibidos no mobile):
  - "CRN-11 00000" (linha 7050)
  - "Transformações Reais" (linha 7103)
  - "CRN Verificado" (linha 7533)
  - "5.0 de avaliação" (linha 7541)
  - "Especialista em Performance" (linha 7574)
- Metadados:
  - Possui <meta name="description"> sem credenciais fictícias.
  - Não possui Open Graph (og:*) nem JSON-LD.
- JavaScript órfão (IDs buscados no JS mas já removidos do HTML):
  - tlInclude, reviewsBadge, leadProgressFill, leadProgressCount.
- CSS repetido:
  - Seletores repetidos em múltiplos blocos (ex.: .scroll-out, .title, .about-section, .reviews__stage, .hero, .btn-primary — parte por media queries, parte resíduo desktop).
- Vídeos antigos pesados ainda presentes em public/videos/ (não usados no mobile):
  - marina-hero-pc-scrub.mp4 (18,8 MB)
  - marina-hero-full-scrub.mp4 (17,3 MB)
  - marina-hero-mobile-running-scrub.mp4 (11,4 MB)
  - marina-hero-scrub.mp4 (5,7 MB)
  - O mobile usa apenas marina-hero-mobile-loop.mp4 (886,6 KB).

--------------------------------------------------
5. MÉTRICAS REAIS DE LABORATÓRIO (CHROME HEADLESS LOCAL)
--------------------------------------------------
Testado localmente em servidor HTTP estático + Chrome Headless (sem Lighthouse CLI instalada no ambiente; sem dados de campo/CrUX para INP).

- 360 x 800:
  - Largura real (scrollWidth): 360 px (sem rolagem horizontal)
  - Altura total (scrollHeight): 9.987 px
  - DOMContentLoaded: 662 ms | Load: 917 ms
  - LCP (lab): 656 ms | CLS (lab): 0 | TBT (lab): 163 ms
  - Erros no console: 0

- 390 x 844 (prioridade principal):
  - Largura real (scrollWidth): 390 px (sem rolagem horizontal)
  - Altura total (scrollHeight): 10.017 px
  - DOMContentLoaded: 95 ms | Load: 194 ms
  - LCP (lab): 92 ms | CLS (lab): 0 | TBT (lab): 0 ms
  - Erros no console: 0

- 430 x 932:
  - Largura real (scrollWidth): 430 px (sem rolagem horizontal)
  - Altura total (scrollHeight): 10.174 px
  - DOMContentLoaded: 92 ms | Load: 147 ms
  - LCP (lab): 116 ms | CLS (lab): 0 | TBT (lab): 0 ms
  - Erros no console: 0

- Peso dos principais arquivos usados no mobile:
  - public/index2.html: 325,6 KB
  - public/videos/marina-hero-mobile-loop.mp4: 886,6 KB (poster: 51,0 KB)
  - public/js/gsap.min.js + ScrollTrigger.min.js: 115,2 KB
  - Imagens .webp (dores, etapas, retrato Marina, BS Design): 24 KB a 124 KB cada
- Lighthouse mobile: indisponível no ambiente local.
- INP: indisponível (sem dados reais de campo).
- Capturas de referência geradas e verificadas em 360x800, 390x844 (hero + página inteira) e 430x932.

