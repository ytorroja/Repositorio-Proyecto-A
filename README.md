# 📘 Proyecto Plantilla (actualizar nombre)

Descripción: Plantilla base para proyectos colaborativos de 3 o 4 personas, con estructura modular y flujo de trabajo sencillo.

---

## 👥 Estructura propuesta del repositorio (actualizar a la real)

Cada responsable trabaja principalmente en su carpeta, pero puede colaborar en otras si es necesario.

```
Proyecto_Plantilla/
│
├── Prototipado/
│   ├── README.md
│   ├── scripts/
│   └── data/
│
├── Fabricacion/
│   ├── README.md
│   ├── materiales/
│   └── modelos/
│
├── Electronica/
│   ├── README.md
│   ├── materiales/
│   └── designs/
│
├── Sonido/
│   ├── README.md
│   ├── recursos/
│   └── modelos/
│
├── Documentacion/
│   ├── README.md
│   ├── recursos/
│   └── documentos/
│
├── Compras/
│   ├── README.md
│   ├── necesidades/
│   ├── pedidos/
│   └── facturas/
│
├── .gitignore
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── tarea_basica.md
    │   └── bug_report.md
    ├── pull_request_template.md
    └── workflows/
        └── check.yml   ← (opcional: validación o CI mínima)
```

---

## 🧩 Flujo de trabajo básico

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Ingenia-IMS/Nombre_del_repositorio.git
   ```

2. **Antes de empezar a trabajar:**

   ```bash
   git pull origin main
   ```

3. **(a) Si es necesario, ir haciendo versiones locales:**

   ```bash
   git add .
   git commit -m "Descripción breve del cambio"
   ```

3. **(b) Tras realizar los cambios, cuando se considere necesario, subirlos al repositorio:**

   ```bash
   git push
   ```

4. **Si hay varias personas editando lo mismo:**

   * Crea una rama y cambiarse a ella:

     ```bash
     git branch nombre_significativo_de_mi_rama
     git switch nombre_significativo_de_mi_rama
     ```
   * Haz los cambios y súbela (si no está creada en el remoto, usa la opción *push -u*):

     ```bash
     git push origin nombre_significativo_de_mi_rama
     ```
   * Cuando queramos fusionarla con la principal
     ```bash
     git switch main
     git merge nombre_significativo_de_mi_rama
     git push
     ```
   * *si hay conflictos, hay que resolverlos a mano*

---

## 🗂️ Gestión de tareas

* Las tareas se gestionan en el **Project** del repositorio (tablero Kanban).
* Cada tarea se crea como una **Issue**.
* Etiquetas recomendadas: `development`, `bug`, etc. (se pueden crear nuevas).

---

## 🎯 Hitos y dependencias

* Define **milestones** para las entregas o fases del proyecto.
* Puedes marcar dependencias entre issues usando:

  ```
  Closes #12
  Depends on #10
  ```

---

## 🧰 Recomendaciones

* Usa [GitHub Desktop](https://desktop.github.com/) si prefieres una interfaz visual.
* Usa commits pequeños y descriptivos.
* Actualiza tu rama principal (`pull`) antes de hacer `push`.

---

