# BBets Redesign - Kompletní Projekt

## Co tento archiv obsahuje

✅ **Zdrojový kód** - celá `src/` složka s aplikací  
✅ **UI komponenty** - kompletní sada shadcn/ui komponent  
✅ **Konfigurace** - všechny config soubory (Vite, PostCSS, TypeScript)  
✅ **Závislosti** - package.json a pnpm-lock.yaml  
✅ **Dokumentace** - guidelines a attributions  
✅ **Styly** - Tailwind CSS téma a default shadcn theme  

❌ **node_modules** - NENÍ v archivu (instaluje se pomocí `pnpm install`)

## Technologie

- **React** - UI framework
- **TypeScript** - programovací jazyk
- **Tailwind CSS v4** - styling
- **Vite** - build tool
- **shadcn/ui** - UI komponenty
- **pnpm** - package manager

## Jak použít projekt

### Rozbalení archivu
```bash
tar -xzf bbets-redesign-complete.tar.gz
```

### Instalace závislostí
```bash
pnpm install
```

### Spuštění projektu
```bash
pnpm dev
```

## Co říct AI

Můžeš AI poslat tento prompt:

> "Mám zde React projekt 'BBets Redesign' postavený na React + TypeScript + Tailwind CSS v4 + Vite. Používá shadcn/ui komponenty. Hlavní soubor je `src/app/App.tsx`. Chci, abys mi pomohl s [tvůj požadavek]."

## Struktura projektu

```
src/
├── app/
│   ├── App.tsx              # Hlavní komponenta
│   └── components/
│       └── ui/              # shadcn/ui komponenty
├── styles/
│   ├── theme.css            # Tailwind téma a tokeny
│   └── fonts.css            # Font importy
package.json                  # Závislosti
vite.config.ts               # Vite konfigurace
```

## Důležité soubory

- **src/app/App.tsx** - vstupní bod aplikace (default export)
- **src/styles/theme.css** - CSS proměnné, tokeny, design system
- **package.json** - všechny závislosti a scripty
- **guidelines/** - návody a dokumentace pro projekt

---

Vytvořeno: 28. května 2026  
Formát: tar.gz (komprimovaný archiv)  
Velikost: ~71 KB (bez node_modules)
