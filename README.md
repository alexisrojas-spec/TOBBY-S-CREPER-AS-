<script>
  // Datos iniciales del menú
  let menuItems = [
    { name: "Crepa de Nutella", description: "Deliciosa crepa con Nutella y fresas", price: "$50" },
    { name: "Frappé de Café", description: "Frappé frío con sabor intenso a café", price: "$40" },
    { name: "Crepa de Queso y Jamón", description: "Clásica crepa salada con queso y jamón", price: "$55" }
  ];

  // Carga datos guardados o usa por defecto
  function loadData() {
    const savedData = localStorage.getItem('tobbysData');
    if (savedData) {
      const data = JSON.parse(savedData);
      // Actualiza campos generales
      document.getElementById('businessName').value = data.businessName;
      document.getElementById('whatsappNumber').value = data.whatsappNumber;
      document.getElementById('primaryColor').value = data.primaryColor;
      document.getElementById('address').value = data.address;
      document.getElementById('reference').value = data.reference;
      document.getElementById('schedule').value = data.schedule;

      // Actualiza textos editables
      for (const field in data.editableTexts) {
        const el = document.querySelector(`[data-field="${field}"]`);
        if (el) el.innerText = data.editableTexts[field];
      }

      // Actualiza menú
      menuItems = data.menuItems || menuItems;
    }
  }

  // Guarda datos en localStorage
  function saveData() {
    const editableTexts = {};
    document.querySelectorAll('.editable').forEach(el => {
      editableTexts[el.dataset.field] = el.innerText.trim();
    });

    const data = {
      businessName: document.getElementById('businessName').value,
      whatsappNumber: document.getElementById('whatsappNumber').value,
      primaryColor: document.getElementById('primaryColor').value,
      address: document.getElementById('address').value,
      reference: document.getElementById('reference').value,
      schedule: document.getElementById('schedule').value,
      editableTexts,
      menuItems
    };
    localStorage.setItem('tobbysData', JSON.stringify(data));
    alert('Cambios guardados correctamente.');
  }

  // Actualiza el nombre del negocio en la página
  function updateBusinessName() {
    const name = document.getElementById('businessName').value;
    document.getElementById('navBusinessName').innerText = name;
    document.getElementById('heroBusinessName').innerText = name + "!";
    document.getElementById('footerBusinessName').innerText = name;
  }

  // Actualiza el número de WhatsApp en los enlaces
  function updateWhatsApp() {
    const number = document.getElementById('whatsappNumber').value.replace(/\D/g, '');
    const url = `https://wa.me/${number}`;
    document.getElementById('navWhatsApp').href = url;
    document.getElementById('heroWhatsApp').href = url;
    document.getElementById('contactWhatsApp').href = url;
  }

  // Actualiza el color principal (gradientes y botones)
  function updateColors() {
    const color = document.getElementById('primaryColor').value;
    // Cambia el gradiente de fondo hero
    document.querySelector('.gradient-bg').style.background = `linear-gradient(135deg, ${color}, #ffd93d, #6bcf7f)`;
    // Cambia color de botones principales
    document.querySelectorAll('.bg-green-500').forEach(btn => {
      btn.style.backgroundColor = color;
      btn.style.borderColor = color;
    });
  }

  // Actualiza dirección, referencia y horarios en la sección contacto
  function updateAddress() {
    const val = document.getElementById('address').value;
    document.getElementById('addressDisplay').innerHTML = val.split('\n').map(line => `<p>${line}</p>`).join('');
  }
  function updateReference() {
    document.getElementById('referenceDisplay').innerText = document.getElementById('reference').value;
  }
  function updateSchedule() {
    document.getElementById('scheduleDisplay').innerText = document.getElementById('schedule').value;
  }

  // Renderiza el menú en la página y en el editor
  function renderMenu() {
    const container = document.getElementById('menuContainer');
    container.innerHTML = '';
    menuItems.forEach((item, index) => {
      const card = document.createElement('div');
      card.className = 'bg-white rounded-2xl p-6 shadow-lg card-hover editable';
      card.contentEditable = false;
      card.dataset.index = index;
      card.innerHTML = `
        <h3 class="text-xl font-bold mb-2" contenteditable="true" data-field="menuItemName${index}">${item.name}</h3>
        <p class="text-gray-600 mb-4" contenteditable="true" data-field="menuItemDesc${index}">${item.description}</p>
        <p class="font-semibold text-orange-500" contenteditable="true" data-field="menuItemPrice${index}">${item.price}</p>
      `;
      container.appendChild(card);
    });

    // Render editor menu items
    renderMenuEditor();
  }

  // Renderiza el editor de menú en el panel lateral
  function renderMenuEditor() {
    const editor = document.getElementById('menuEditor');
    editor.innerHTML = '';
    menuItems.forEach((item, index) => {
      const div = document.createElement('div');
      div.className = 'menu-item';
      div.innerHTML = `
        <input type="text" placeholder="Nombre" value="${item.name}" onchange="updateMenuItem(${index}, 'name', this.value)" class="w-full mb-2 p-2 border rounded-lg" />
        <textarea placeholder="Descripción" class="w-full mb-2 p-2 border rounded-lg" onchange="updateMenuItem(${index}, 'description', this.value)">${item.description}</textarea>
        <input type="text" placeholder="Precio" value="${item.price}" onchange="updateMenuItem(${index}, 'price', this.value)" class="w-full mb-2 p-2 border rounded-lg" />
        <button class="delete-btn" onclick="deleteMenuItem(${index})"><i class="fas fa-trash"></i> Eliminar</button>
      `;
      editor.appendChild(div);
    });
  }

  // Actualiza un item del menú
  function updateMenuItem(index, field, value) {
    menuItems[index][field] = value;
    renderMenu();
  }

  // Agrega un nuevo item al menú
  function addMenuItem() {
    menuItems.push({ name: "Nuevo Producto", description: "Descripción aquí", price: "$0" });
    renderMenu();
  }

  // Elimina un item del menú
  function deleteMenuItem(index) {
    if (confirm('¿Eliminar este producto?')) {
      menuItems.splice(index, 1);
      renderMenu();
    }
  }

  // Resetea todo a valores por defecto
  function resetToDefault() {
    if (confirm('¿Restaurar la página a su estado original? Se perderán los cambios no guardados.')) {
      localStorage.removeItem('tobbysData');
      location.reload();
    }
  }

  // Exporta el HTML actual para descargar
  function exportHTML() {
    // Clona el body para limpiar atributos de edición
    const clone = document.body.cloneNode(true);
    clone.querySelectorAll('.editable').forEach(el => {
      el.removeAttribute('contenteditable');
      el.classList.remove('editable');
    });
    clone.querySelectorAll('#editPanel, .edit-toggle').forEach(el => el.remove());

    const htmlContent = `
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>${document.getElementById('businessName').value} - Página</title>
<link href="https://cdn.tailwindcss.com" rel="stylesheet" />
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet" />
<style>
  body { font-family: 'Poppins', sans-serif; }
  .gradient-bg { background: linear-gradient(135deg, ${document.getElementById('primaryColor').value}, #ffd93d, #6bcf7f); }
</style>
</head>
<body class="bg-gray-50">
${clone.innerHTML}
</body>
</html>`;

    const blob = new Blob([htmlContent], { type: 'text/html' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'tobbys_creperias.html';
    a.click();
    URL.revokeObjectURL(url);
  }

  // Alterna el panel de edición
  function toggleEditPanel() {
    document.getElementById('editPanel').classList.toggle('active');
  }

  // Sincroniza cambios de contenido editable con datos y renderiza
  function syncEditableContent() {
    document.querySelectorAll('.editable[contenteditable="true"]').forEach(el => {
      el.addEventListener('input', () => {
        const field = el.dataset.field;
        if (!field) return;
        // Actualiza editableTexts en localStorage
        const savedData = JSON.parse(localStorage.getItem('tobbysData') || '{}');
        savedData.editableTexts = savedData.editableTexts || {};
        savedData.editableTexts[field] = el.innerText.trim();
        localStorage.setItem('tobbysData', JSON.stringify(savedData));
      });
    });
  }

  // Inicialización
  window.onload = () => {
    loadData();
    updateBusinessName();
    updateWhatsApp();
    updateColors();
    updateAddress();
    updateReference();
    updateSchedule();
    renderMenu();
    syncEditableContent();

    // También actualiza textos editables al perder foco para guardar cambios
    document.querySelectorAll('.editable[contenteditable="true"]').forEach(el => {
      el.addEventListener('blur', () => {
        saveData();
      });
    });
  };
</script>
