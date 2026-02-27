<script setup>
import { ref } from 'vue'

const emit = defineEmits(['registrar'])

const alumno = ref({
  numeroControl: '',
  nombre: '',
  edad: '',
  semestre: '',
  carrera: '',
  materias: [],
  especialidad: [],
  actividades: [],
  email: ''
})

const materiaNueva = ref('')

const agregarMateria = () => {
  if (materiaNueva.value.trim() !== '') {
    alumno.value.materias.push(materiaNueva.value)
    materiaNueva.value = ''
  }
}

const registrarAlumno = () => {
  emit('registrar', { ...alumno.value })

  alumno.value = {
    numeroControl: '',
    nombre: '',
    edad: '',
    semestre: '',
    carrera: '',
    materias: [],
    especialidad: [],
    actividades: [],
    email: ''
  }
}
</script>

<template>
  <div class="card shadow p-4">
    <h4 class="text-success mb-3">Registro de Alumno</h4>

    <form @submit.prevent="registrarAlumno">

      <div class="row">
        <div class="col-md-4 mb-3">
          <input class="form-control" placeholder="No. Control" v-model="alumno.numeroControl" required>
        </div>

        <div class="col-md-4 mb-3">
          <input class="form-control" placeholder="Nombre Completo" v-model="alumno.nombre" required>
        </div>

        <div class="col-md-4 mb-3">
          <input type="number" class="form-control" placeholder="Edad" v-model="alumno.edad" required>
        </div>
      </div>

      <div class="row">
        <div class="col-md-4 mb-3">
          <select class="form-select" v-model="alumno.semestre" required>
            <option disabled value="">Semestre</option>
            <option v-for="n in 8" :key="n">{{ n }}</option>
          </select>
        </div>

        <div class="col-md-4 mb-3">
          <input class="form-control" placeholder="Carrera" v-model="alumno.carrera">
        </div>

        <div class="col-md-4 mb-3">
          <input type="email" class="form-control" placeholder="Email" v-model="alumno.email">
        </div>
      </div>

      <!-- Materias -->
      <div class="mb-3">
        <div class="input-group">
          <input class="form-control" placeholder="Agregar materia" v-model="materiaNueva">
          <button type="button" class="btn btn-success" @click="agregarMateria">
            Agregar
          </button>
        </div>

        <div class="mt-2">
          <span class="badge bg-primary me-2"
                v-for="(m, index) in alumno.materias"
                :key="index">
            {{ m }}
          </span>
        </div>
      </div>

      <!-- Especialidad -->
      <div class="mb-3">
        <label class="me-3">
          <input type="checkbox" value="IA" v-model="alumno.especialidad"> IA
        </label>

        <label class="me-3">
          <input type="checkbox" value="Redes" v-model="alumno.especialidad"> Redes
        </label>

        <label>
          <input type="checkbox" value="Web" v-model="alumno.especialidad"> Web
        </label>
      </div>

      <!-- Actividades -->
      <div class="mb-3">
        <label class="me-3">
          <input type="checkbox" value="Fútbol" v-model="alumno.actividades"> Fútbol
        </label>

        <label class="me-3">
          <input type="checkbox" value="Danza" v-model="alumno.actividades"> Danza
        </label>

        <label>
          <input type="checkbox" value="Música" v-model="alumno.actividades"> Música
        </label>
      </div>

      <button class="btn btn-primary w-100">
        Registrar Alumno
      </button>

    </form>
  </div>
</template>