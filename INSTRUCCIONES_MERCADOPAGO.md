# Instrucciones para Integrar Mercado Pago - Café Encanto

## ✅ Lo que ya está implementado

Tu sitio web de **Café Encanto** ya cuenta con:

1. ✅ **Backend funcionando con Supabase** para guardar órdenes
2. ✅ **Sistema de carrito de compras** completo
3. ✅ **Formulario de checkout** con validación
4. ✅ **Códigos de descuento** (ENCANTO15, PRIMERACOMPRA, BIENVENIDO10)
5. ✅ **Cálculo automático de envío** (gratis desde $80.000)
6. ✅ **Webhook endpoint** para recibir notificaciones de pago

## 🔧 Próximos Pasos: Conectar Mercado Pago

### 1. Crear cuenta en Mercado Pago

1. Ve a https://www.mercadopago.com.co
2. Crea tu cuenta comercial
3. Completa tu perfil de vendedor
4. Obtén tus credenciales:
   - **Public Key** (para el frontend)
   - **Access Token** (para el backend)

### 2. Instalar SDK de Mercado Pago

En el frontend, necesitarás instalar:
```bash
npm install @mercadopago/sdk-react
```

### 3. Configurar Variables de Entorno

En Supabase, necesitas agregar estas variables secretas:
- `MERCADOPAGO_ACCESS_TOKEN` (tu Access Token privado)
- `MERCADOPAGO_PUBLIC_KEY` (tu Public Key)

### 4. Actualizar el CheckoutDialog.tsx

Reemplaza la sección de pago actual con el SDK de Mercado Pago:

```typescript
import { initMercadoPago, Payment } from '@mercadopago/sdk-react';

// En el componente
initMercadoPago('TU_PUBLIC_KEY');

// En el botón de pago, crear preferencia de pago
const createPaymentPreference = async () => {
  const response = await fetch('/api/create-payment', {
    method: 'POST',
    body: JSON.stringify({
      orderId: order.id,
      amount: total,
      items: items
    })
  });
  const { preferenceId } = await response.json();
  // Redirigir a Mercado Pago
  window.location.href = `https://www.mercadopago.com.co/checkout/v1/redirect?pref_id=${preferenceId}`;
};
```

### 5. Crear Endpoint de Pago en el Backend

Agregar en `/supabase/functions/server/index.tsx`:

```typescript
app.post("/make-server-f5e284ea/create-payment", async (c) => {
  const accessToken = Deno.env.get('MERCADOPAGO_ACCESS_TOKEN');
  const { orderId, amount, items } = await c.req.json();
  
  // Crear preferencia de pago en Mercado Pago
  const preference = {
    items: items.map(item => ({
      title: item.name,
      quantity: item.quantity,
      unit_price: item.price,
    })),
    back_urls: {
      success: "https://tu-sitio.com/success",
      failure: "https://tu-sitio.com/failure",
      pending: "https://tu-sitio.com/pending"
    },
    notification_url: "https://TU_PROJECT_ID.supabase.co/functions/v1/make-server-f5e284ea/webhooks/mercadopago",
    external_reference: orderId,
  };

  const response = await fetch('https://api.mercadopago.com/checkout/preferences', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(preference),
  });

  const data = await response.json();
  return c.json({ preferenceId: data.id });
});
```

### 6. Configurar Webhooks

1. En tu panel de Mercado Pago, ve a "Configuración" > "Webhooks"
2. Agrega esta URL:
   ```
   https://TU_PROJECT_ID.supabase.co/functions/v1/make-server-f5e284ea/webhooks/mercadopago
   ```
3. Selecciona los eventos: `payment`, `merchant_order`

El webhook ya está implementado y actualizará automáticamente el estado de la orden.

## 💰 Métodos de Pago Disponibles en Colombia

Con Mercado Pago tendrás acceso a:
- ✅ Tarjetas de crédito (Visa, Mastercard, American Express)
- ✅ Tarjetas de débito
- ✅ PSE (Pagos Seguros en Línea)
- ✅ Efectivo (Efecty, Baloto, etc.)
- ✅ Nequi
- ✅ Daviplata

## 📊 Comisiones de Mercado Pago Colombia

- **Tarjetas de crédito**: ~3.99% + $800 por transacción
- **PSE**: ~3.49% + $800 por transacción
- **Efectivo**: ~3.49% + $800 por transacción

## 🔐 Seguridad

- ✅ Mercado Pago está certificado PCI-DSS Level 1
- ✅ Todos los pagos son procesados en servidores seguros
- ✅ Tu tienda nunca maneja datos de tarjetas directamente
- ✅ Protección contra fraude incluida

## 📱 Testing

Mercado Pago ofrece tarjetas de prueba:
- **Tarjeta aprobada**: 5031 7557 3453 0604
- **CVV**: 123
- **Fecha**: Cualquier fecha futura

## 🎯 Alternativas a Mercado Pago

Si prefieres otras opciones:

### Wompi (Colombia)
- Comisiones más bajas (~2.99%)
- Muy fácil integración
- Específico para Colombia
- https://wompi.co

### PayU
- Popular en Colombia
- Similar a Mercado Pago
- https://payu.com.co

## 📞 Soporte

¿Necesitas ayuda?
- Mercado Pago: https://www.mercadopago.com.co/ayuda
- Documentación: https://www.mercadopago.com.co/developers/es/docs

---

**Tu sitio está 90% listo para recibir pagos reales. Solo falta conectar las credenciales de Mercado Pago!** 🎉
