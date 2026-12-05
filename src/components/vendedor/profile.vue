<template>
  <div class="leads-page">
    <MenuCrm activo="Perfil" />

    <!-- Contenido Principal -->
    <main class="main-content">
      <!-- Cabecera con saludo y botón de filtros -->
      <div class="header-top">
        <!-- Usamos interpolación de Vue para el nombre dinámico -->
        <!-- Círculo de la foto -->
        <div class="profile-avatar" @click="abrirVentanaFoto" role="button" tabindex="0" @keyup.enter="abrirVentanaFoto">
          <img
            v-if="fotoUrl"
            :src="fotoUrl"
            alt="Foto de perfil"
            class="avatar-img"
            :style="estiloAjusteFoto"
          />
          <div v-else class="avatar-placeholder">
            <span>Subir foto</span>
          </div>
        </div>

        <!-- Input oculto para cargar archivo de imagen -->
        <input 
          ref="fileInput" 
          type="file" 
          accept="image/*" 
          style="display: none;" 
          @change="alCambiarFoto" 
          />
    </div>

      <h1 class="greeting"> Hola, {{ datosPerfil.nombre }}</h1>
      <p v-if="errorCarga" class="mensaje-perfil mensaje-error">{{ errorCarga }}</p>
      <section class="profile-form">
        <!--Fila 1-->
        <div class="form-row">
          <div class="form-group full-width">
            <label>Nombre</label>
            <input 
              type="text" 
              v-model="datosPerfil.nombre" 
              class="input-dark" 
              readonly
            />
          </div>
        </div>

        <!--Fila 2-->
        <div class="form-row">
          <div class="form-group flex-grow">
              <label for="gmail">Gmail</label>
            <input
              type="email"  
              :value="datosPerfil.gmail"
              id="gmail" 
              class="input-dark"
              readonly
            />
        </div>
      </div>

      <!--Fila 3: en Supabase el empleado no tiene telefono, se muestra la cedula y el rol-->
      <div class="form-row">
          <div class="form-group short-width">
            <label>Cédula</label>
            <input 
              type="text" 
              :value="datosPerfil.cedula"
              class="input-dark" 
              readonly
            />
      </div>

          <div class="form-group short-width">
            <label>Rol</label>
            <input
              class="input-dark" 
              type="text" 
              :value="datosPerfil.rol"
              readonly
            />
          </div>
        </div>
      </section>

      <!-- Cambio de contraseña: al guardar se cierran todas las sesiones y se vuelve al login -->
      <section class="profile-form">
        <div class="header-section-accion">
          <button 
            type="button" 
            class="btn-perfil btn-perfil-secundario" 
            @click="mostrarCambioClave = !mostrarCambioClave"
          >
            {{ mostrarCambioClave ? 'Cancelar cambio' : 'Cambiar contraseña' }}
          </button>
        </div>

        <!-- Formulario: solo se renderiza si mostrarCambioClave es true -->
        <form v-if="mostrarCambioClave" @submit.prevent="CambiarContrasena" class="password-form-container">
          
          <div class="form-row">
            <div class="form-group full-width">
              <label for="pass-actual">Contraseña Actual</label>
              <input 
                type="password" 
                id="pass-actual" 
                v-model="claves.actual" 
                class="input-dark" 
                required 
              />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group short-width">
              <label for="pass-nueva">Nueva Contraseña</label>
              <input 
                type="password" 
                id="pass-nueva" 
                v-model="claves.nueva" 
                class="input-dark" 
                required 
              />
            </div>

            <div class="form-group short-width">
              <label for="pass-repetida">Repetir Contraseña</label>
              <input 
                type="password" 
                id="pass-repetida" 
                v-model="claves.repetida" 
                class="input-dark" 
                required 
              />
            </div>
          </div>

          <p v-if="mensajeClave" class="mensaje-perfil" :class="{ 'mensaje-error': errorClave }">
            {{ mensajeClave }}
          </p>

          <div class="acciones-perfil">
            <button type="submit" class="btn-perfil" :disabled="guardando">
              {{ guardando ? 'Guardando...' : 'Guardar contraseña' }}
            </button>
          </div>
        </form>

        <!-- Botón de Cerrar Sesión (siempre visible fuera del formulario de contraseña) -->
        <div class="acciones-perfil-separado">
          <button type="button" class="btn-perfil btn-danger" @click="CerrarSesion">
            Cerrar sesión
          </button>
        </div>
      </section>
    </main>

    <ModalCrm v-if="mostrarVentanaFoto" titulo="Foto de perfil" @cerrar="cerrarVentanaFoto">
      <div class="foto-modal-contenido">
        <div class="foto-modal-preview">
          <img
            v-if="fotoUrl"
            :src="fotoUrl"
            alt="Vista previa de la foto de perfil"
            :style="estiloAjusteFoto"
          />
          <span v-else>Sin foto de perfil</span>
        </div>

        <div class="foto-modal-acciones">
          <button type="button" class="foto-btn foto-btn-cambiar" @click="seleccionarFoto">
            {{ fotoUrl ? 'Cambiar foto' : 'Colocar foto' }}
          </button>
          <button v-if="fotoUrl" type="button" class="foto-btn foto-btn-editar" @click="editarFoto">
            {{ editandoFoto ? 'Cerrar edición' : 'Editar imagen' }}
          </button>
          <button v-if="fotoUrl" type="button" class="foto-btn foto-btn-quitar" @click="eliminarFoto">
            Quitar foto
          </button>
        </div>

        <div v-if="editandoFoto && fotoUrl" class="foto-controles">
          <label>
            Zoom
            <input v-model.number="fotoEscala" type="range" min="1" max="2" step="0.05" />
          </label>
          <div class="foto-posiciones" aria-label="Posición de la imagen">
            <button type="button" :class="{ activo: fotoPosicion === 'center' }" @click="fotoPosicion = 'center'">Centro</button>
            <button type="button" :class="{ activo: fotoPosicion === 'top' }" @click="fotoPosicion = 'top'">Arriba</button>
            <button type="button" :class="{ activo: fotoPosicion === 'bottom' }" @click="fotoPosicion = 'bottom'">Abajo</button>
            <button type="button" :class="{ activo: fotoPosicion === 'left' }" @click="fotoPosicion = 'left'">Izquierda</button>
            <button type="button" :class="{ activo: fotoPosicion === 'right' }" @click="fotoPosicion = 'right'">Derecha</button>
          </div>
        </div>
      </div>

      <template #pie>
        <button v-if="editandoFoto" type="button" class="btn-secundario" @click="restablecerAjustes">Restablecer</button>
        <button type="button" class="btn-primario" @click="cerrarVentanaFoto">Listo</button>
      </template>
    </ModalCrm>
  </div>
</template>


<script setup>
import MenuCrm from './MenuCrm.vue'
import ModalCrm from './contactos/ModalCrm.vue'
import { computed, onMounted, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

import { mensajeDeError } from '@/services/api'
import { cambiarContrasena, cerrarSesion, obtenerPerfilSesion } from '@/services/auth'

const router = useRouter()

// Datos del empleado con sesion iniciada (GET /api/auth/me)
const datosPerfil = ref({ saludo: '', nombre: '', id: '', gmail: '', cedula: '', rol: '' })
const errorCarga = ref('')
const fotoUrl = ref(null)
const fileInput = ref(null)
const mostrarVentanaFoto = ref(false)
const editandoFoto = ref(false)
const fotoEscala = ref(1)
const fotoPosicion = ref('center')

const claveFotoPerfil = (empleadoId) => `rr_foto_perfil_${empleadoId}`
const claveAjustesFotoPerfil = (empleadoId) => `rr_ajustes_foto_perfil_${empleadoId}`

const estiloAjusteFoto = computed(() => ({
  transform: `scale(${fotoEscala.value})`,
  objectPosition: fotoPosicion.value,
}))

const cargarAjustesFoto = (empleadoId) => {
  try {
    const ajustes = JSON.parse(localStorage.getItem(claveAjustesFotoPerfil(empleadoId)) || 'null')
    fotoEscala.value = ajustes?.escala >= 1 && ajustes?.escala <= 2 ? ajustes.escala : 1
    fotoPosicion.value = ['center', 'top', 'bottom', 'left', 'right'].includes(ajustes?.posicion)
      ? ajustes.posicion
      : 'center'
  } catch {
    fotoEscala.value = 1
    fotoPosicion.value = 'center'
  }
}

const guardarAjustesFoto = () => {
  if (!datosPerfil.value.id) return
  try {
    localStorage.setItem(claveAjustesFotoPerfil(datosPerfil.value.id), JSON.stringify({
      escala: fotoEscala.value,
      posicion: fotoPosicion.value,
    }))
  } catch {
    // Los ajustes siguen visibles durante esta sesión aunque no puedan persistirse.
  }
}

const cargarFotoGuardada = (empleadoId) => {
  try {
    fotoUrl.value = localStorage.getItem(claveFotoPerfil(empleadoId))
    cargarAjustesFoto(empleadoId)
  } catch {
    fotoUrl.value = null
  }
}

onMounted(async () => {
  try {
    const perfil = await obtenerPerfilSesion()
    datosPerfil.value = {
      saludo: perfil.nombre,
      nombre: [perfil.nombre, perfil.apellido].filter(Boolean).join(' '),
      id: perfil.id,
      gmail: perfil.correo,
      cedula: perfil.cedula ?? '',
      rol: perfil.esAdmin ? 'Administrador' : 'Vendedor',
    }
    cargarFotoGuardada(perfil.id)
  } catch (e) {
    errorCarga.value = mensajeDeError(e)
  }
})

// Variable para controlar si los campos de contraseña son visibles
const mostrarCambioClave = ref(false)

const claves = reactive({ actual: '', nueva: '', repetida: '' })
const mensajeClave = ref('')
const errorClave = ref(false)
const guardando = ref(false)

const CambiarContrasena = async () => {
  if (claves.nueva !== claves.repetida) {
    mensajeClave.value = 'Las contraseñas nuevas no coinciden.'
    errorClave.value = true
    return
  }
  guardando.value = true
  try {
    mensajeClave.value = (await cambiarContrasena('EMPLEADO', claves.actual, claves.nueva)).mensaje
    errorClave.value = false
    
    // Ocultar el formulario tras guardar exitosamente
    setTimeout(() => {
      mostrarCambioClave.value = false
      router.push('/crm/login')
    }, 1500)

  } catch (e) {
    mensajeClave.value = mensajeDeError(e)
    errorClave.value = true
  } finally {
    claves.actual = ''
    claves.nueva = ''
    claves.repetida = ''
    guardando.value = false
  }
}

const CerrarSesion = async () => {
  await cerrarSesion()
  router.push('/crm/login')
}

// Abrir el selector de archivos al hacer clic en el círculo
const seleccionarFoto = () => {
  fileInput.value.click()
}

// Cargar la foto seleccionada y guardarla para que siga visible al recargar
const alCambiarFoto = (event) => {
  const file = event.target.files[0]
  if (!file) return

  const reader = new FileReader()
  reader.onload = (e) => {
    const imagen = e.target.result
    fotoUrl.value = imagen

    try {
      if (datosPerfil.value.id) {
        localStorage.setItem(claveFotoPerfil(datosPerfil.value.id), imagen)
        restablecerAjustes()
        guardarAjustesFoto()
      }
    } catch {
      // Si la imagen excede el límite de almacenamiento del navegador,
      // sigue visible durante esta sesión pero no puede persistir al recargar.
      errorCarga.value = 'La imagen es demasiado grande para guardarla en el navegador.'
    }
  }
  reader.readAsDataURL(file)
}

// Quitar / borrar la foto
const eliminarFoto = () => {
  fotoUrl.value = null
  editandoFoto.value = false
  restablecerAjustes()
  if (datosPerfil.value.id) {
    try {
      localStorage.removeItem(claveFotoPerfil(datosPerfil.value.id))
      localStorage.removeItem(claveAjustesFotoPerfil(datosPerfil.value.id))
    } catch {
      // No hay almacenamiento disponible; se quita al menos en pantalla.
    }
  }
  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

// Variables y métodos para la edición de la foto
const abrirVentanaFoto = () => {
  mostrarVentanaFoto.value = true
}

const cerrarVentanaFoto = () => {
  guardarAjustesFoto()
  editandoFoto.value = false
  mostrarVentanaFoto.value = false
}

const editarFoto = () => {
  editandoFoto.value = !editandoFoto.value
}

const restablecerAjustes = () => {
  fotoEscala.value = 1
  fotoPosicion.value = 'center'
}
</script>

<style scoped src="./profile.css"></style>
