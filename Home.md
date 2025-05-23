Welcome to the sistema-de-salud-app-web wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Software de Salud</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet" />
  <style>
    body {
      background-image: url('https://assets.onecompiler.app/43h7gcqvq/43j334fky/doctor-estetoscopio-cerca_23-2149191355.avif');
      background-size: cover;
      background-repeat: no-repeat;
      background-position: center;
    }
  </style>
</head>
<body class="bg-gray-100 bg-opacity-80 min-h-screen flex flex-col items-center justify-center">

  <div id="login-container" class="bg-white bg-opacity-90 rounded-xl p-10 shadow-lg w-full max-w-md mt-8">
    <h1 class="text-2xl font-bold text-center text-blue-800 mb-6">Iniciar Sesión - Sistema de Salud</h1>
    <form id="login-form" class="space-y-4">
      <input type="text" id="username" placeholder="Usuario" class="w-full px-4 py-2 border rounded" required />
      <input type="password" id="password" placeholder="Contraseña" class="w-full px-4 py-2 border rounded" required />
      <button type="submit" class="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700">Ingresar</button>
    </form>
    <div id="error-message" class="text-red-600 text-sm mt-2"></div>
  </div>

  <div id="dashboard" class="hidden w-full max-w-5xl bg-white bg-opacity-90 rounded-xl p-10 shadow-lg mt-8">
    <div class="flex justify-between mb-4">
      <h2 class="text-2xl font-bold text-green-700">Panel de Control - Registro de Pacientes</h2>
      <button onclick="cerrarSesion()" class="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600">Cerrar Sesión</button>
    </div>

    <form id="patient-form" class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <input type="text" name="nombre" placeholder="Nombre del paciente" class="px-4 py-2 border rounded" required />
      <input type="number" name="edad" placeholder="Edad" class="px-4 py-2 border rounded" required />
      <input type="text" name="documento" placeholder="Documento de identidad" class="px-4 py-2 border rounded" required />
      <input type="text" name="telefono" placeholder="Teléfono" class="px-4 py-2 border rounded" required />
      <textarea name="motivo" placeholder="Motivo de consulta" class="px-4 py-2 border rounded col-span-1 md:col-span-2"></textarea>
      <select name="medico" class="px-4 py-2 border rounded" required>
        <option value="Dr. Pérez">Dr. Pérez</option>
        <option value="Dra. García">Dra. García</option>
        <option value="Dr. Rodríguez">Dr. Rodríguez</option>
      </select>
      <button type="submit" class="bg-green-600 text-white py-2 rounded col-span-1 md:col-span-2 hover:bg-green-700">Registrar Paciente</button>
    </form>
    <div id="registro-exitoso" class="text-green-600 text-sm mt-4"></div>

    <div class="flex justify-between items-center mt-4">
      <button onclick="navegarPaciente(-1)" class="bg-yellow-500 text-white px-4 py-2 rounded">⬅ Atrás</button>
      <button onclick="navegarPaciente(1)" class="bg-yellow-500 text-white px-4 py-2 rounded">Adelante ➡</button>
    </div>

    <h3 class="text-xl font-semibold text-gray-700 mt-8">Pacientes Registrados</h3>
    <table class="w-full mt-4 table-auto border-collapse">
      <thead>
        <tr class="bg-green-100">
          <th class="border px-4 py-2">Nombre</th>
          <th class="border px-4 py-2">Edad</th>
          <th class="border px-4 py-2">Documento</th>
          <th class="border px-4 py-2">Teléfono</th>
          <th class="border px-4 py-2">Motivo</th>
          <th class="border px-4 py-2">Médico Asignado</th>
          <th class="border px-4 py-2">Acciones</th>
        </tr>
      </thead>
      <tbody id="tabla-pacientes"></tbody>
    </table>
    <button onclick="exportarCSV()" class="mt-4 bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">Exportar CSV</button>
  </div>

  <!-- Modal editable -->
  <div id="modal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-lg shadow-lg p-6 w-full max-w-md">
      <h3 class="text-lg font-bold mb-4">Editar Paciente</h3>
      <form id="modal-form" class="space-y-2">
        <input type="text" id="modal-nombre" class="w-full border rounded px-2 py-1" />
        <input type="number" id="modal-edad" class="w-full border rounded px-2 py-1" />
        <input type="text" id="modal-documento" class="w-full border rounded px-2 py-1" />
        <input type="text" id="modal-telefono" class="w-full border rounded px-2 py-1" />
        <textarea id="modal-motivo" class="w-full border rounded px-2 py-1"></textarea>
        <input type="text" id="modal-medico" class="w-full border rounded px-2 py-1" disabled />
        <button type="submit" class="bg-green-600 text-white px-4 py-2 rounded">Guardar Cambios</button>
        <button type="button" onclick="cerrarModal()" class="bg-red-500 text-white px-4 py-2 rounded">Cerrar</button>
      </form>
    </div>
  </div>

  <script>
    const loginForm = document.getElementById('login-form');
    const errorMessage = document.getElementById('error-message');
    const loginContainer = document.getElementById('login-container');
    const dashboard = document.getElementById('dashboard');
    const patientForm = document.getElementById('patient-form');
    const tablaPacientes = document.getElementById('tabla-pacientes');
    const registroExitoso = document.getElementById('registro-exitoso');
    const modal = document.getElementById('modal');
    const modalForm = document.getElementById('modal-form');

    let pacientes = [];
    let pacienteActualIndex = -1;
    let pacienteSeleccionado = null;

    loginForm.addEventListener('submit', function(e) {
      e.preventDefault();
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;
      if (username === 'admin' && password === '1234') {
        loginContainer.classList.add('hidden');
        dashboard.classList.remove('hidden');
        errorMessage.textContent = '';
        renderizarTabla();
      } else {
        errorMessage.textContent = 'Usuario o contraseña incorrectos';
      }
    });

    patientForm.addEventListener('submit', function(e) {
      e.preventDefault();
      const formData = new FormData(patientForm);
      const nuevoPaciente = {
        nombre: formData.get('nombre'),
        edad: formData.get('edad'),
        documento: formData.get('documento'),
        telefono: formData.get('telefono'),
        motivo: formData.get('motivo'),
        medico: formData.get('medico'),
      };
      pacientes.push(nuevoPaciente);
      registroExitoso.textContent = 'Paciente registrado correctamente.';
      renderizarTabla();
      patientForm.reset();
    });

    function renderizarTabla() {
      tablaPacientes.innerHTML = '';
      pacientes.forEach((paciente, index) => {
        const row = document.createElement('tr');
        row.innerHTML = `
          <td class="border px-4 py-2">${paciente.nombre}</td>
          <td class="border px-4 py-2">${paciente.edad}</td>
          <td class="border px-4 py-2">${paciente.documento}</td>
          <td class="border px-4 py-2">${paciente.telefono}</td>
          <td class="border px-4 py-2">${paciente.motivo}</td>
          <td class="border px-4 py-2">${paciente.medico}</td>
          <td class="border px-4 py-2">
            <button onclick="editarPaciente(${index})" class="bg-yellow-500 text-white px-2 py-1 rounded">Editar</button>
          </td>`;
        tablaPacientes.appendChild(row);
      });
    }

    function editarPaciente(index) {
      pacienteSeleccionado = index;
      const paciente = pacientes[index];
      document.getElementById('modal-nombre').value = paciente.nombre;
      document.getElementById('modal-edad').value = paciente.edad;
      document.getElementById('modal-documento').value = paciente.documento;
      document.getElementById('modal-telefono').value = paciente.telefono;
      document.getElementById('modal-motivo').value = paciente.motivo;
      document.getElementById('modal-medico').value = paciente.medico;
      modal.classList.remove('hidden');
    }

    modalForm.addEventListener('submit', function(e) {
      e.preventDefault();
      if (pacienteSeleccionado !== null) {
        pacientes[pacienteSeleccionado] = {
          nombre: document.getElementById('modal-nombre').value,
          edad: document.getElementById('modal-edad').value,
          documento: document.getElementById('modal-documento').value,
          telefono: document.getElementById('modal-telefono').value,
          motivo: document.getElementById('modal-motivo').value,
          medico: document.getElementById('modal-medico').value,
        };
        renderizarTabla();
        cerrarModal();
      }
    });

    function cerrarModal() {
      modal.classList.add('hidden');
    }

    function exportarCSV() {
      let csv = 'Nombre,Edad,Documento,Teléfono,Motivo,Médico\n';
      pacientes.forEach(p => {
        csv += `${p.nombre},${p.edad},${p.documento},${p.telefono},${p.motivo},${p.medico}\n`;
      });
      const blob = new Blob([csv], { type: 'text/csv' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'pacientes.csv';
      a.click();
    }

    function navegarPaciente(direccion) {
      if (pacientes.length === 0) return;
      pacienteActualIndex += direccion;
      if (pacienteActualIndex < 0) pacienteActualIndex = pacientes.length - 1;
      if (pacienteActualIndex >= pacientes.length) pacienteActualIndex = 0;
      editarPaciente(pacienteActualIndex);
    }

    function cerrarSesion() {
      dashboard.classList.add('hidden');
      loginContainer.classList.remove('hidden');
      loginForm.reset();
    }
  </script>
</body>
</html>
