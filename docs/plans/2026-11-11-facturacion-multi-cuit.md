# Facturación Multi-Emisor (Doble CUIT ARCA) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implementar soporte integral para facturación multi-emisor (doble CUIT ante ARCA/AFIP y comprobantes en X), permitiendo al operador alternar dinámicamente entre emisores desde el POS sin alterar el histórico ni colisionar comprobantes.

**Architecture:** El backend mantendrá un pool de instancias de `WsaaService` y `WsfeService` indexadas por CUIT, consultando y autorizando comprobantes (A, B, NC, ND) con el punto de venta y credenciales del emisor seleccionado. El frontend desacoplará el logo y membrete fijos del PDF/Ticket mediante perfiles en `useSettingsStore`, y proporcionará en `PosScreen` un selector de emisor memoizado y no bloqueante que aplica las mejores prácticas de React (Vercel React Best Practices).

**Tech Stack:** NestJS, Prisma ORM, PostgreSQL, TypeScript, `arca-sdk`, React Native / Expo, TailwindCSS / NativeWind, `@react-pdf/renderer`, Zustand.

**Spec:** [informe_implementacion_multi_cuit.md](file:///C:/Users/feder/.gemini/antigravity/brain/e69aa7e6-744e-47de-9198-6b41686627b0/informe_implementacion_multi_cuit.md)

---

## Global Constraints

- **Preservación Histórica:** Todo comprobante anterior a la puesta en marcha mantendrá implícita o explícitamente `issuerCuit = '20399487723'`, renderizando el membrete de BSR Obras.
- **Sin colisión en Base de Datos:** Los emisores operarán en Puntos de Venta fiscales independientes (`0003` para CUIT 1, `0004` o asignado para CUIT 2), manteniendo la unicidad física y lógica.
- **Cobertura Comprobantes X:** Todo comprobante comercial no fiscal (presupuesto / remito en X) debe utilizar el membrete y logo del emisor seleccionado en el POS.
- **Vercel React Best Practices:**
  - Evitar componentes en línea (`rerender-no-inline-components`): el selector de emisor debe ser un componente independiente fuera de `PosScreen`.
  - State derivado sin `useEffect` (`rerender-derived-state-no-effect`).
  - Lecturas diferidas de Zustand (`rerender-defer-reads`): consumir solo las propiedades atómicas necesarias mediante selectores.
  - Callbacks estables con `functional setState` (`rerender-functional-setstate`).
  - Sin waterfalls asíncronos (`async-parallel`): resolver dependencias y consultas en paralelo donde corresponda.

---

## Plan de Tareas (Tasks)

### Task 1: Migración no destructiva de Prisma para `issuerCuit` en `Sale`

**Files:**
- Modify: `back-fc/prisma/schema.prisma:217-268`
- Generated: `back-fc/node_modules/@prisma/client`

**Interfaces:**
- Produces: Campo opcional `issuerCuit String? @default("20399487723") @map("issuer_cuit") @db.VarChar(11)` en el modelo `Sale`.

- [x] **Step 1: Escribir especificación de esquema con fallback seguro**
- [x] **Step 2: Modificar `back-fc/prisma/schema.prisma` agregando `issuerCuit`**
- [x] **Step 3: Ejecutar generación de cliente Prisma (`npx prisma generate`)**

---

### Task 2: Backend - Pool Multi-Emisor en `ArcaService`

**Files:**
- Modify: `back-fc/src/arca/arca.service.ts`
- Modify: `back-fc/src/arca/dto/fiscal-voucher.dto.ts`
- Modify: `back-fc/.env.example`
- Test: `back-fc/src/arca/arca.service.spec.ts`

**Interfaces:**
- Consumes: Variables de entorno `ARCA_CUIT`, `ARCA_CERT_PATH`, `ARCA_KEY_PATH`, `ARCA_PTO_VTA`, `ARCA_CUIT_2`, `ARCA_CERT_PATH_2`, `ARCA_KEY_PATH_2`, `ARCA_PTO_VTA_2`.
- Produces: 
  - `arcaService.getWsaa(cuit?: string): WsaaService | null`
  - `arcaService.getIssuerConfig(cuit?: string): { cuit: string; pointOfSale: string }`
  - `arcaService.getAvailableIssuers(): Array<{ cuit: string; pointOfSale: string; isDefault: boolean }>`
  - `arcaService.obtenerProximoNumeroAutorizado(pointOfSale: string, afipCbteTipo: number, issuerCuit?: string): Promise<number>`
  - `arcaService.solicitarCAE(params: FiscalVoucherRequestParams): Promise<FiscalVoucherResponse>`

- [x] **Step 1: Escribir tests unitarios para `ArcaService` multi-emisor (`arca.service.spec.ts`)**
- [x] **Step 2: Implementar pool de emisores y mapa de instancias en `ArcaService`**
- [x] **Step 3: Ejecutar tests y verificar pase completo (5/5 PASSED)**

---

### Task 3: Backend - Endpoint de Emisores y Soporte en `SalesService`

**Files:**
- Modify: `back-fc/src/arca/arca.controller.ts`
- Modify: `back-fc/src/sales/sales.service.ts`
- Modify: `back-fc/src/sales/dto/create-sale.dto.ts`

**Interfaces:**
- Produces: 
  - `GET /api/v1/arca/issuers`: retorna la lista de emisores configurados `[{ cuit, pointOfSale, isDefault }]`.
  - `createSale(dto: CreateSaleDto)`: asigna el punto de venta fiscal correcto según el emisor y persiste `issuerCuit`.

- [x] **Step 1: Agregar campo opcional `issuerCuit?: string` en `CreateSaleDto`**
- [x] **Step 2: Enrutar `targetCuit` y punto de venta fiscal dinámico en `SalesService`**
- [x] **Step 3: Exponer `@Get('issuers')` en `ArcaController`**
- [x] **Step 4: Compilar backend con NestJS CLI (`nest build` limpio, código 0)**

---

### Task 4: Frontend - Store de Emisores Multi-Perfil (`useSettingsStore.ts`)

**Files:**
- Modify: `front-fc/src/store/useSettingsStore.ts`

**Interfaces:**
- Produces:
  - `interface BusinessIssuer { id, name, cuit, condicionIva, iibb, startActivity, address, phone, email, fiscalPointOfSale, logoKey }`
  - `issuers: Record<string, BusinessIssuer>`
  - `selectedIssuerId: string`
  - `setSelectedIssuerId: (id: string) => void`
  - `updateIssuer: (id: string, partial: Partial<BusinessIssuer>) => void`
  - `getActiveIssuer: () => BusinessIssuer`

- [x] **Step 1: Actualizar interfaz `AppSettings` y valores predeterminados en `DEFAULT_ISSUERS`**
- [x] **Step 2: Implementar migración automática en el middleware `merge` de persistencia**

---

### Task 5: Frontend - Componente Selector de Emisor en POS con Vercel Best Practices

**Files:**
- Create: `front-fc/src/features/pos/components/IssuerSelector.tsx`
- Modify: `front-fc/src/features/pos/screens/PosScreen.tsx`
- Modify: `front-fc/src/utils/salePayloadAdapter.ts`
- Modify: `front-fc/src/api/sales.api.ts`

**Interfaces:**
- Produces: `<IssuerSelector selectedIssuerId={...} onSelectIssuer={...} />`
- Best Practices aplicadas: `rerender-no-inline-components`, `rerender-memo`, `rerender-defer-reads`.

- [x] **Step 1: Crear `IssuerSelector.tsx` memoizado y accesible**
- [x] **Step 2: Integrar `IssuerSelector` en la cabecera de `PosScreen.tsx` al lado del selector de Cliente**
- [x] **Step 3: Propagar `issuerCuit` en `salePayloadAdapter.ts` y `sales.api.ts`**

---

### Task 6: Frontend - Membrete Dinámico y Logos en PDF / Tickets (`InvoicePdfDocument.tsx`)

**Files:**
- Create: `front-fc/src/assets/issuerLogos.ts`
- Create: `front-fc/assets/images/logo_emisor2.png` (placeholder/fallback listo)
- Modify: `front-fc/src/utils/pdf/InvoicePdfDocument.tsx`
- Modify: `front-fc/src/features/settings/screens/AjustesScreen.tsx`

**Interfaces:**
- Produces: `getIssuerLogo(logoKey)` y resolución dinámica de membrete en base a `sale.issuerCuit`.

- [x] **Step 1: Crear catálogo de logos exportable `issuerLogos.ts`**
- [x] **Step 2: Desacoplar constantes hardcodeadas de `InvoicePdfDocument.tsx` vinculándolas a `matchedIssuer`**
- [x] **Step 3: Agregar soporte visual multi-emisor con pestañas en `AjustesScreen.tsx`**

---

### Task 7: Verificación Integral End-to-End y Tolerancia a Fallos

**Checks:**
- [x] **Step 1: Compilación de NestJS Backend (`nest build` -> Código 0)**
- [x] **Step 2: Pruebas unitarias de multi-emisor y ARCA (`jest arca.service.spec` -> 5/5 PASSED)**
- [x] **Step 3: Typecheck estricto de TypeScript en Frontend (`tsc --noEmit` -> Código 0)**
