# Sistema de Hover Nativo VTEX (Método Simples)

## 🎯 Como funciona (Método Oficial VTEX)

✅ **Hover nativo do VTEX** - Usa a funcionalidade built-in
✅ **Automático** - Pega a segunda imagem do produto automaticamente
✅ **Sem CSS complexo** - Apenas algumas linhas de configuração

## 📝 Configuração atual

O hover está configurado com:
```json
"hoverImage": {
  "criteria": "index",
  "index": 1
}
```

**Isso significa:**
- `criteria: "index"` = Usar imagem por posição
- `index: 1` = Usar a segunda imagem (índice 1) como hover

## 🎨 Opções de critério disponíveis

### 1. Por posição (atual):
```json
"hoverImage": {
  "criteria": "index",
  "index": 1
}
```

### 2. Por SKU (alternativo):
```json
"hoverImage": {
  "criteria": "sku"
}
```

### 3. Por label (mais avançado):
```json
"hoverImage": {
  "criteria": "label",
  "label": "hover"
}
```

## � Como adicionar imagens no catálogo

### No admin VTEX:
1. **Catálogo** > **Produtos e SKUs**
2. **Editar produto**
3. **Adicionar segunda imagem** na mesma ordem
4. **Primeira imagem** = Principal
5. **Segunda imagem** = Hover (automático!)

## ✨ Vantagens do método nativo

- ✅ **Menos código** (só algumas linhas)
- ✅ **Performance melhor** (otimizado pelo VTEX)
- ✅ **Mais confiável** (não depende de CSS complexo)
- ✅ **Responsivo nativo** (funciona automaticamente)
- ✅ **Fácil manutenção** (gerenciado pelo catálogo)

## 🚀 Para aplicar em outros produtos

**Método 1 - Global (Recomendado):**
Aplicar em todos os `product-summary-image` do tema

**Método 2 - Específico:**
Aplicar apenas nos blocos que você quer

## 🎯 CSS atual (super simples)

Apenas efeitos visuais sutis:
- Escala de 1.02x no hover
- Sombra suave
- Transições de 0.3s

## 🔄 Migração completa

**ANTES:** 100+ linhas de CSS complexo
**AGORA:** 15 linhas de CSS + configuração JSON nativa

**Resultado:** Mesmo efeito, código mais limpo e confiável!
