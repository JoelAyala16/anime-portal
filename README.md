# Anime Portal v3 (MongoDB Atlas + React + Tailwind)
CRUD con **descripción**, **personajes**, **año**, **estudio**, **temporadas**, **múltiples imágenes**; modal galería con **slider autoplay + thumbnails**; **chatbot** con tarjetas e imagen y botón **“Ver más”**; **tema claro/oscuro** con switch.

## 1) Backend
```bash
cd backend
cp .env.example .env    # pega tu cadena de Atlas en MONGO_URI
npm install
npm run dev             # o npm start
# API: http://localhost:5000
```
- Seed automático: inserta animes con varias imágenes y personajes si la colección está vacía.
- Imágenes servidas en `/uploads`.

## 2) Frontend
```bash
cd frontend
npm install
# opcional: .env.development con REACT_APP_API=http://localhost:5000
npm start
# App: http://localhost:3000
```

## Accesibilidad
- Foco visible, alt en imágenes, labels en inputs.
- Galería navegable con teclado (Esc, ←, →), indicador “Imagen X de Y”.
- Chatbot con botones y roles ARIA.
