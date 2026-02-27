<script setup>
const props = defineProps({
  alumnos: Array
})

const emit = defineEmits(['eliminar'])

const eliminarAlumno = (index) => {
  emit('eliminar', index)
}
</script>

<template>
  <div class="card shadow p-4">
    <h4 class="text-primary mb-3">Listado de Alumnos</h4>

    <div class="table-responsive">
      <table class="table table-striped table-hover">
        <thead class="table-dark">
          <tr>
            <th>No. Control</th>
            <th>Nombre</th>
            <th>Edad</th>
            <th>Semestre</th>
            <th>Carrera</th>
            <th>Materias</th>
            <th>Especialidad</th>
            <th>Actividades</th>
            <th></th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="(a, index) in alumnos" :key="index">
            <td>{{ a.numeroControl }}</td>
            <td>{{ a.nombre }}</td>
            <td>{{ a.edad }}</td>
            <td>{{ a.semestre }}</td>
            <td>{{ a.carrera }}</td>
            <td>{{ a.materias.join(', ') }}</td>
            <td>{{ a.especialidad.join(', ') }}</td>
            <td>{{ a.actividades.join(', ') }}</td>
            <td>
              <button 
                class="btn btn-danger btn-sm"
                @click="eliminarAlumno(index)">
                Eliminar
              </button>
            </td>
          </tr>

          <tr v-if="alumnos.length === 0">
            <td colspan="9" class="text-center">
              No hay alumnos registrados
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>