# ⚡ ClipMaker — AI Viral Moments

> Envie seu vídeo. A IA encontra o momento mais impactante e entrega um clip pronto para dominar o feed.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![HTML](https://img.shields.io/badge/HTML-5-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-yellow)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-blue)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Upload%20API-purple)

---

## 📌 Sobre o Projeto

**ClipMaker** é uma aplicação web que usa inteligência artificial para identificar automaticamente o trecho mais viral de um vídeo e gerar um clip editado, pronto para redes sociais.

O usuário faz upload do vídeo, a IA analisa a transcrição e retorna o corte com início e fim otimizados — tudo em segundos, sem precisar de editor de vídeo.

---

## 🚀 Funcionalidades

- 📤 **Upload via Cloudinary** — envio direto pelo widget integrado
- 🔤 **Transcrição automática** — gerada pelo Cloudinary após o upload
- 🤖 **Análise por IA (Gemini 2.5 Flash)** — identifica o momento mais impactante
- ✂️ **Corte automático** — usa parâmetros nativos do Cloudinary (`so_` / `eo_`)
- ▶️ **Preview inline** — o clip aparece direto na página, pronto para download
- ✨ **UI animada** — GSAP + glassmorphism com design escuro e responsivo

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML + CSS + JavaScript | Frontend (zero frameworks) |
| [Tailwind CSS](https://tailwindcss.com/) | Estilização utilitária |
| [GSAP](https://gsap.com/) | Animações de entrada e transições |
| [Lucide Icons](https://lucide.dev/) | Ícones SVG |
| [Cloudinary](https://cloudinary.com/) | Upload, transcrição e transformação de vídeo |
| [Gemini 2.5 Flash](https://ai.google.dev/) | Análise do conteúdo e seleção do momento viral |

---

## ⚙️ Como Funciona

```
1. Usuário insere a Gemini API Key
2. Faz upload do vídeo via widget do Cloudinary
3. Cloudinary gera a transcrição automaticamente (.transcript)
4. ClipMaker busca a transcrição em polling
5. Transcrição é enviada ao Gemini 2.5 Flash com um prompt especializado
6. Gemini retorna o intervalo ideal: so_<inicio>,eo_<fim>
7. ClipMaker monta a URL de transformação do Cloudinary
8. O clip é exibido diretamente na página
```

---

## 🔧 Configuração e Uso

### Pré-requisitos

- Conta no [Cloudinary](https://cloudinary.com/) com um **Upload Preset** configurado
- Chave de API do [Google Gemini](https://aistudio.google.com/apikey)

### Rodando localmente

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/clipmaker.git

# Entre na pasta
cd clipmaker

# Abra o arquivo no navegador (sem necessidade de servidor)
open index.html
```

> ⚠️ Por ser um projeto estático (HTML puro), basta abrir o `index.html` no navegador.

### Configurando suas credenciais

No arquivo `index.html`, localize e substitua as variáveis:

```javascript
const app = {
  cloudName:    'SEU_CLOUD_NAME',   // Seu Cloud Name no Cloudinary
  uploadPreset: 'SEU_UPLOAD_PRESET' // Seu Upload Preset (modo unsigned)
}
```

A **Gemini API Key** é inserida pelo próprio usuário na interface, sem necessidade de configuração no código.

---

## 📁 Estrutura do Projeto

```
clipmaker/
├── index.html       # Aplicação completa (single-file)
└── README.md        # Documentação
```

> O projeto é intencionalmente um único arquivo HTML para facilitar o deploy e o compartilhamento.

---

## 🗺️ Roadmap

- [x] Upload de vídeo via Cloudinary
- [x] Integração com Gemini para detecção do momento viral
- [x] Preview do clip na página
- [ ] Download direto do clip gerado
- [ ] Suporte a múltiplos formatos (9:16 para Reels/TikTok)
- [ ] Histórico de clips gerados
- [ ] Campo para instruções personalizadas ao prompt
- [ ] Deploy na Vercel/Netlify

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para sugerir melhorias:

1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Commit suas mudanças (`git commit -m 'feat: adiciona nova feature'`)
4. Push para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

---

## ⚠️ Aviso de Segurança

> **Nunca commite sua API Key no repositório.** A chave do Gemini é inserida pelo usuário diretamente na interface e nunca é armazenada. Para projetos em produção, considere mover as chamadas de API para um backend.

---

## 📄 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

---

<p align="center">Feito com ⚡ e IA</p>
