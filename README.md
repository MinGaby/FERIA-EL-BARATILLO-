# FERIA-EL-BARATILLO-
// ============================================================
// EJERCICIO 1: Modificación de la Velocidad de la Pirueta
// ============================================================
// CAMBIO REALIZADO EN SCRIPT.JS:
//   - velocidad original: 1  →  velocidad nueva: 3
//   - Efecto: el texto se mueve 3 veces más rápido
//
// RESPUESTA A LAS PREGUNTAS:
//   • Con velocidad = 3  → El texto va MÁS RÁPIDO 
//   • Con velocidad = 0.5 → El texto va MÁS LENTO
// ============================================================
// --- VARIABLES DE ANIMACIÓN (Ejercicio 1 — velocidad modificada)---
let posX = 200;
let velocidad = 3;  // ← CAMBIADO de 1 a 3 (también de 3 a 0.5)

// ============================================================
// EJERCICIO 2: Personalización del Color Multimedia
// ============================================================
// CAMBIOS REALIZADOS EN LOS COLORES DEL CANVAS EN SCRIPT.JS:
//   - Fondo del letrero:  #ef4444 (rojo)   → #2e1065 (morado oscuro)
//   - Marco decorativo:   #f59e0b (dorado) → #22c55e (verde brillante)
//
// EFECTO: El letrero adopta una temática nocturna
// ============================================================
//
 // 2. Fondo del letrero — CAMBIADO a morado oscuro (#2e1065)
    ctx.fillStyle = '#2e1065';  // ← Era #ef4444 (rojo original)
    ctx.fillRect(10, 10, 380, 60);

    // 3. Marco brillante — CAMBIADO a verde brillante (#22c55e)
    ctx.strokeStyle = '#22c55e';  // ← Era #f59e0b (dorado original)
    ctx.lineWidth = 4;
    ctx.strokeRect(15, 15, 370, 40);
<!-- ============================================================
     EJERCICIO 3: Expansión del Catálogo de Feria
     ============================================================
     CAMBIOS REALIZADOS EN INDEX.HTML:
       - Se añadió "Sartén antiadherente" después de "Encendedor"
       - Cada botón nuevo usa mostrarDetalle() con parámetros propios
     ============================================================ -->

     <!-- PRODUCTO NUEVO AÑADIDO EN EJERCICIO 3 
Instrucción cumplida: botón extra debajo de "Encendedor" con nombre, 
precio y descripción propios              -->
                    <button class="btn-producto" 
                    onclick="mostrarDetalle('Sartén Antiadherente', '$12', 'Sartén de 28cm con recubrimiento antiadherente duradero, apta para todo tipo de cocinas.')"> 
                    Sartén Antiadherente 
                </button>
     
