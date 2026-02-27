<script setup>
import { ref } from 'vue'
import AlumnoForm from './components/AlumnoForm.vue'
import AlumnoLista from './components/AlumnoLista.vue'

const alumnos = ref([])

const agregarAlumno = (nuevoAlumno) => {
  alumnos.value.push(nuevoAlumno)
}

const eliminarAlumno = (index) => {
  alumnos.value.splice(index, 1)
}
</script>

<template>
  <div class="container mt-5">
    <h1 class="text-center text-primary mb-4">
      Sistema de Inscripción
    </h1>

    <AlumnoForm @registrar="agregarAlumno" />

    <hr class="my-4">

    <AlumnoLista 
      :alumnos="alumnos" 
      @eliminar="eliminarAlumno"
    />
  </div>
</template>