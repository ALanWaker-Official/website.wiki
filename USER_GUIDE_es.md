# ALanWaker Guía del Usuario

¡Bienvenido a ALanWaker! Una aplicación minimalista de Wake-on-LAN con soporte para Atajos y control por voz de Siri.

## 📱 Uso Básico

### Agregar un Dispositivo

1. Abre la aplicación ALanWaker
2. Toca el botón "+" en la esquina inferior derecha
3. Completa la información del dispositivo:
   - **Nombre del Dispositivo**: Dale a tu dispositivo un nombre memorable (ej. "Mi PC")
   - **Dirección MAC**: La dirección MAC del adaptador de red (formato: AA:BB:CC:DD:EE:FF)
   - **Dirección IP** (opcional): La dirección IP de red local del dispositivo
   - **Modo de Envío**:
     - Modo Broadcast (recomendado): Envía el paquete de activación a toda la red local
     - Modo Directo: Envía el paquete de activación directamente a la IP especificada
4. Toca "Guardar"

### Despertar un Dispositivo

En la pantalla principal, toca una tarjeta de dispositivo para enviar la señal de activación.

## 🎯 Usar Atajos

### Configuración en iOS

1. **Agregar Dispositivos en ALanWaker**
   - Asegúrate de haber agregado los dispositivos que deseas despertar

2. **Mantener Presionado el Ícono de la App**
   - Mantén presionado el ícono de ALanWaker en tu pantalla de inicio
   - Aparecerán hasta 4 dispositivos usados frecuentemente como acciones rápidas
   - Toca para despertar rápidamente el dispositivo correspondiente

3. **Crear Atajos de Siri**
   
   Método 1: Usando la App de Atajos
   - Abre la app integrada "Atajos"
   - Toca "+" en la esquina superior derecha para crear un nuevo atajo
   - Toca "Añadir Acción"
   - Busca "ALanWaker" o "Abrir App"
   - Selecciona "Abrir App" → Elige ALanWaker
   - Toca el nombre del atajo y renómbralo a "Despertar Mi PC"
   - Toca "Listo"

   Método 2: Usando Sugerencias de Siri
   - Abre "Ajustes" → "Siri y Buscar"
   - Encuentra ALanWaker
   - Añade desde "Atajos Sugeridos"

4. **Usar Control por Voz de Siri**
   - Di: "Oye Siri, despierta mi PC"
   - O: "Oye Siri, ejecuta despertar mi PC"

### Configuración en Android

1. **Mantener Presionado el Ícono de la App**
   - Mantén presionado el ícono de ALanWaker en tu pantalla de inicio
   - Aparecerán hasta 4 dispositivos usados frecuentemente como acciones rápidas
   - Toca para despertar rápidamente el dispositivo correspondiente

2. **Agregar Atajos a la Pantalla de Inicio**
   - Mantén presionado el ícono de la app
   - Arrastra la acción rápida a tu pantalla de inicio
   - Crea íconos de activación con un solo toque en tu escritorio

3. **Usar Google Assistant**
   - Di: "OK Google, abre ALanWaker"
   - Luego toca el dispositivo que deseas despertar

## 💡 Consejos y Trucos

### Asegúrate de que el Dispositivo Soporte Wake-on-LAN

Antes de usar, asegúrate de que tu dispositivo objetivo tenga Wake-on-LAN habilitado:

**PC con Windows:**
1. Abre el "Administrador de Dispositivos"
2. Encuentra tu adaptador de red, haz clic derecho y selecciona "Propiedades"
3. Ve a la pestaña "Administración de Energía"
4. Marca "Permitir que este dispositivo reactive el equipo"
5. Ve a la pestaña "Opciones Avanzadas"
6. Encuentra "Wake on Magic Packet" o "Wake on LAN" y configúralo como "Habilitado"

**Configuración del BIOS:**
1. Reinicia tu computadora y entra al BIOS (generalmente Del o F2)
2. Encuentra las opciones de administración de energía
3. Habilita "Wake on LAN" o "PME Event Wake Up"
4. Guarda y sal

### Obtener la Dirección MAC

**Windows:**
```
Abre el Símbolo del Sistema y escribe: ipconfig /all
Busca "Dirección Física"
```

**macOS:**
```
Abre la Terminal y escribe: ifconfig
Busca la dirección "ether"
```

**Linux:**
```
Abre la Terminal y escribe: ip link show
o: ifconfig
```

### Requisitos de Red

- Los dispositivos deben estar en la misma red local
- El router necesita soportar reenvío de paquetes broadcast
- Para el modo directo, necesitas conocer la dirección IP del dispositivo
- Algunos routers pueden requerir configuración de reenvío de puertos (puerto UDP 9)

## ❓ Preguntas Frecuentes

**P: ¿Por qué falla la activación?**
- Verifica si el dispositivo tiene Wake-on-LAN habilitado
- Confirma que la dirección MAC esté ingresada correctamente
- Asegúrate de que el dispositivo y el teléfono estén en la misma red local
- Intenta cambiar el modo de envío (broadcast/directo)

**P: ¿No puedes encontrar ALanWaker en Atajos?**
- Asegúrate de haber abierto la app al menos una vez
- Intenta reiniciar tu teléfono
- Verifica si tu versión de iOS soporta Atajos

**P: ¿Siri no reconoce el atajo?**
- Asegúrate de que el nombre del atajo sea claro y fácil de entender
- Intenta volver a grabar la frase de Siri
- Verifica la configuración de idioma de Siri

**P: ¿Puedo despertar dispositivos remotamente?**
- Esta app solo soporta activación en red local
- La activación remota requiere reenvío de puertos del router y soporte de DNS dinámico

## 📞 Soporte y Comentarios

Si encuentras problemas o tienes sugerencias, por favor envía un Issue en GitHub.

---

¡Disfruta! 🚀
