# EzquiZo

**FPS de horror roguelike basado en la mitología chilena.** Hecho en Unreal Engine 5.7 (C++).

Recorre el **Lago Rojo** con un revólver, una escopeta, una carabina, una Gatling y una katana mientras las criaturas del folclor chilote salen de la oscuridad. Cuanto más miedo pasas, más se rompe tu cordura… y más fuerte se vuelve la horda.

> 🎮 **Descargar la demo jugable (Windows):** ve a [Releases](../../releases/latest) y baja el `.zip`. Descomprímelo y abre `EzquiZo.exe`. No necesitas tener Unreal instalado.

![Bestiario](img/bestiario.png)

## Qué hay en la demo

- **7 criaturas de la mitología chilena en 3D** con animación procedural y física al recibir golpes: Imbunche, Trauco, Camahueto, Pincoya, Fiura, Basilisco y el jefe **Rey Tué-Tué**.
- **Armas del viejo oeste en 3D** (revólver, escopeta de dos cañones, carabina de palanca y ametralladora Gatling) y una **katana**.
- **Oleadas roguelike** con mejoras al subir de nivel: doble salto, katana de viento, balas locas, revólver veloz, evasión y más. Puedes **cambiar** (R) o **descartar** (Shift + 1/2/3) las mejoras que te ofrecen.
- **Cordura**: la oscuridad te enloquece y aparecen alucinaciones. Si la cordura llega al **máximo** empieza la **Sobrecarga**: la oleada no termina, llega una horda sin fin que sube de nivel y te da más botín. La única forma de salir es bajar la cordura a 0 (luz, fogatas).
- **Ranking** de cuánto aguantas en la Sobrecarga, por dificultad.
- **Logros (bestiario)**: con 10 bajas de una criatura se desbloquea su lámina y su historia; con 20, su **colgante** (su cabeza), que puedes colgar en tus armas desde el **Arsenal**.
- **Pesos ($)** y **fogatas** estilo Dark Souls para recuperar cordura.

![Colgantes](img/colgantes.png)

## Cómo jugar

1. Ve a **[Releases](../../releases/latest)** y descarga `EzquiZo-Demo-v0.1.0-Windows.zip`.
2. Descomprime **toda** la carpeta (no lo ejecutes desde dentro del zip).
3. Abre `EzquiZo.exe`.

- Si Windows dice que falta Visual C++: instala `Engine\Extras\Redist\en-us\vc_redist.x64.exe` (viene en el zip).
- Si aparece SmartScreen ("Windows protegió su PC"): *Más información → Ejecutar de todas formas*. Pasa con cualquier juego indie sin firma digital.

**Requisitos:** Windows 10/11 64 bits y una tarjeta gráfica compatible con DirectX 12.

## Controles

| Acción | Tecla |
|---|---|
| Moverse / mirar | WASD / mouse |
| Disparar / atacar con la katana | Click izquierdo |
| **Parry** con la katana (bloquea golpes y devuelve proyectiles) | Click derecho |
| Revólver veloz (si tienes la mejora) | Click derecho con el revólver |
| Recargar | R |
| Cambiar de arma | 1 katana · 2 revólver · 3 escopeta · 4 carabina · 5 Gatling · rueda del mouse |
| Saltar (doble salto con la mejora) | Espacio |
| Correr / agacharse | Shift / Ctrl (C para alternar) |
| Interactuar (encender fogatas, recoger) | E |
| Elegir mejora · cambiar opciones · descartar | 1/2/3 · R · Shift + 1/2/3 |
| Pausa | Esc o P |
| Stats | K |
![Armas con colgante](img/armas.png)

---
Demo v0.1.0 · Hecho por FelipeM73 con Unreal Engine 5.7.
