<!-- app.vue -->
<template>
  <div class="min-h-screen bg-gradient-to-br from-indigo-900 via-purple-900 to-pink-900 overflow-x-hidden">
    <!-- Navegación -->
    <UContainer>
      <nav class="flex items-center justify-between py-6 animate-fade-in-down">
        <div class="flex items-center space-x-2 animate-bounce-in">
          <UIcon name="i-heroicons-rocket-launch" class="text-2xl text-primary animate-pulse" />
          <h1 class="text-xl font-bold text-white">DesarrolloTotal</h1>
        </div>
        
        <div class="hidden md:flex items-center space-x-8">
          <UButton variant="ghost" color="white" class="hover:scale-105 transition-transform duration-300" @click="scrollTo('caracteristicas')" >Características</UButton>
          <UButton variant="ghost" color="white" class="hover:scale-105 transition-transform duration-300" @click="scrollTo('demo')" >Demo</UButton>
          <UButton variant="ghost" color="white" class="hover:scale-105 transition-transform duration-300" @click="scrollTo('contacto')" >Contacto</UButton>
          <UButton color="primary"  class="hover:scale-110 transform transition-all duration-300 shadow-lg hover:shadow-xl" >Comenzar</UButton>
        </div>

        <UButton 
          class="md:hidden animate-pulse" 
          icon="i-heroicons-bars-3" 
          variant="ghost" 
          color="white"
          @click="mobileMenuOpen = !mobileMenuOpen"
        />
      </nav>

      <!-- Menú Móvil -->
      <div 
        v-if="mobileMenuOpen" 
        class="md:hidden bg-gray-800/90 backdrop-blur-sm rounded-lg p-4 mb-6 animate-fade-in-up"
      >
        <div class="flex flex-col space-y-3">
          <UButton variant="ghost" color="white" block class="hover:translate-x-2 transition-transform duration-300" @click="scrollTo('caracteristicas')" >Características</UButton>
          <UButton variant="ghost" color="white" block class="hover:translate-x-2 transition-transform duration-300" @click="scrollTo('demo')" >Demo</UButton>
          <UButton variant="ghost" color="white" block class="hover:translate-x-2 transition-transform duration-300" @click="scrollTo('contacto')" >Contacto</UButton>
          <UButton color="primary" block class="hover:scale-105 transition-transform duration-300">Comenzar</UButton>
        </div>
      </div>
    </UContainer>

    <!-- Sección Hero -->
    <UContainer class="py-20">
      <div class="text-center space-y-8 animate-fade-in-up">
        <div class="space-y-4">
          <h1 class="text-4xl md:text-6xl font-bold text-white leading-tight animate-slide-in-left">
            Construye Aplicaciones
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-400 animate-pulse">
              Full-Stack
            </span>
            Modernas
          </h1>
          <p class="text-xl text-gray-300 max-w-3xl mx-auto animate-slide-in-right">
            Aprende desarrollo full-stack con Nuxt 4, renderizado del lado del servidor, 
            rutas API, integración con bases de datos y componentes UI hermosos.
          </p>
        </div>

        <div class="flex flex-col sm:flex-row gap-4 justify-center animate-bounce-in">
          <UButton 
            color="primary" 
            class="shadow-2xl hover:shadow-purple-500/25 transform hover:scale-110 transition-all duration-500 animate-pulse-slow"
            size="lg" 
          >
            <UIcon name="i-heroicons-academic-cap" class="mr-2" />
            Empezar a Aprender
            <UIcon name="i-heroicons-arrow-right" class="ml-2 animate-bounce-x" />
          </UButton>
          <UButton 
            variant="outline" 
            color="white" 
            class="backdrop-blur-sm border-2 hover:bg-white/10 transform hover:scale-105 transition-all duration-300"
            size="lg"
            @click="scrollTo('demo')"
          >
            <UIcon name="i-heroicons-play-circle" class="mr-2 animate-spin-slow" />
            Ver Demo
          </UButton>
        </div>

        <!-- Estadísticas -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8 pt-16">
          <div 
            v-for="(stat, index) in estadisticas" 
            :key="stat.etiqueta" 
            class="text-center transform transition-all duration-500 hover:scale-110 animate-fade-in-up"
            :style="{ animationDelay: `${index * 0.2}s` }"
          >
            <div class="text-3xl font-bold text-white animate-count-up">{{ stat.valor }}</div>
            <div class="text-gray-400">{{ stat.etiqueta }}</div>
          </div>
        </div>
      </div>
    </UContainer>

    <!-- Partículas flotantes de fondo -->
    <div class="fixed inset-0 pointer-events-none">
      <div 
        v-for="i in 20" 
        :key="i"
        class="absolute w-2 h-2 bg-white/20 rounded-full animate-float"
        :style="{ 
          left: Math.random() * 100 + '%', 
          top: Math.random() * 100 + '%',
          animationDelay: Math.random() * 10 + 's',
          animationDuration: (Math.random() * 10 + 10) + 's'
        }"
      />
    </div>

    <!-- Sección Características -->
    <section id="caracteristicas" class="py-20 bg-black/20 backdrop-blur-sm relative">
      <UContainer>
        <div class="text-center mb-16 animate-fade-in-up">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
            Todo lo que Necesitas para Desarrollo Full-Stack
          </h2>
          <p class="text-gray-300 text-lg max-w-2xl mx-auto">
            Domina el desarrollo web moderno con nuestra plataforma de aprendizaje integral
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <UCard 
            v-for="(caracteristica, index) in caracteristicas" 
            :key="caracteristica.titulo"
            class="bg-gray-800/80 backdrop-blur-sm border-gray-700 hover:border-purple-500 transition-all duration-500 hover:scale-105 hover:-translate-y-2 group animate-slide-in-up"
            :style="{ animationDelay: `${index * 0.1}s` }"
          >
            <template #header>
              <div class="flex items-center space-x-3">
                <UIcon 
                  :name="caracteristica.icono" 
                  class="text-2xl text-purple-400 group-hover:animate-bounce transition-all duration-300" 
                />
                <h3 class="text-xl font-semibold text-white group-hover:text-purple-300 transition-colors duration-300">
                  {{ caracteristica.titulo }}
                </h3>
              </div>
            </template>
            
            <p class="text-gray-300 group-hover:text-white transition-colors duration-300">
              {{ caracteristica.descripcion }}
            </p>
            
            <template #footer>
              <UButton 
                variant="ghost" 
                color="purple" 
                size="sm"
                class="group-hover:scale-105 transition-transform duration-300"
              >
                Saber Más
                <UIcon name="i-heroicons-arrow-right" class="ml-1 group-hover:animate-bounce-x" />
              </UButton>
            </template>
          </UCard>
        </div>
      </UContainer>
    </section>

    <!-- Sección Demo -->
    <section id="demo" class="py-20 relative">
      <UContainer>
        <div class="text-center mb-16 animate-fade-in-up">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
            Demo Interactivo
          </h2>
          <p class="text-gray-300 text-lg">
            Prueba nuestro sistema de datos en tiempo real y manejo de formularios
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
          <!-- Demo de Datos en Tiempo Real -->
          <UCard class="bg-gray-800/80 backdrop-blur-sm border-gray-700 transform transition-all duration-500 hover:scale-105 animate-slide-in-left">
            <template #header>
              <div class="flex items-center justify-between">
                <h3 class="text-xl font-semibold text-white">Datos en Tiempo Real</h3>
                <UBadge color="green" variant="soft" class="animate-pulse">En Vivo</UBadge>
              </div>
            </template>

            <div class="space-y-4">
              <div class="flex items-center justify-between p-4 bg-gray-700/50 rounded-lg hover:bg-gray-600/50 transition-colors duration-300">
                <span class="text-gray-300">Hora del Servidor:</span>
                <span class="text-white font-mono animate-fade-in">{{ tiempoServidor }}</span>
              </div>
              
              <div class="flex items-center justify-between p-4 bg-gray-700/50 rounded-lg hover:bg-gray-600/50 transition-colors duration-300">
                <span class="text-gray-300">Número Aleatorio:</span>
                <span class="text-white font-mono text-2xl animate-bounce">{{ numeroAleatorio }}</span>
              </div>

              <UButton 
              color="primary"
              :loading="cargando"
              block
              class="transform hover:scale-105 transition-all duration-300"
              @click="obtenerDatos" 
              >
                <UIcon name="i-heroicons-arrow-path" class="mr-2" :class="{ 'animate-spin': cargando }" />
                Actualizar Datos
              </UButton>
            </div>
          </UCard>

          <!-- Demo de Formulario de Contacto -->
          <UCard class="bg-gray-800/80 backdrop-blur-sm border-gray-700 transform transition-all duration-500 hover:scale-105 animate-slide-in-right">
            <template #header>
              <h3 class="text-xl font-semibold text-white">Formulario de Contacto</h3>
            </template>

            <UForm :state="formulario" class="space-y-4 flex flex-col w-full h-full" @submit="enviarFormulario" >
              <UFormGroup label="Nombre" required>
                <UInput 
                  v-model="formulario.nombre" 
                  placeholder="Tu nombre completo"
                  class="transition-all duration-300 w-full focus:scale-105"
                />
              </UFormGroup>

              <UFormGroup label="Email" required>
                <UInput 
                  v-model="formulario.email" 
                  type="email"
                  placeholder="tu@email.com"
                  class="transition-all duration-300 w-full focus:scale-105"
                />
              </UFormGroup>

              <UFormGroup label="Teléfono">
                <UInput 
                  v-model="formulario.telefono" 
                  placeholder="+56 9 xxxx xxxx"
                  class="transition-all duration-300 w-full focus:scale-105"
                />
              </UFormGroup>

              <UFormGroup label="Mensaje" required>
                <UTextarea 
                  v-model="formulario.mensaje" 
                  placeholder="Cuéntanos sobre tu proyecto..."
                  rows="4"
                  class="transition-all duration-300 w-full focus:scale-105"
                />
              </UFormGroup>

              <UButton 
                type="submit" 
                :loading="enviando"
                color="primary"
                block
                class="transform hover:scale-105 transition-all duration-300"
              >
                <UIcon name="i-heroicons-paper-airplane" class="mr-2" :class="{ 'animate-bounce': enviando }" />
                Enviar Mensaje
              </UButton>
            </UForm>

            <div v-if="estadoFormulario" class="mt-4 animate-fade-in">
              <UAlert
                :color="estadoFormulario.tipo === 'success' ? 'green' : 'red'"
                :title="estadoFormulario.titulo"
                :description="estadoFormulario.mensaje"
                class="animate-slide-in-up"
              />
            </div>
          </UCard>
        </div>
      </UContainer>
    </section>

    <!-- Sección Contacto -->
    <section id="contacto" class="py-20 bg-black/20 backdrop-blur-sm">
      <UContainer>
        <div class="text-center mb-16 animate-fade-in-up">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
            ¿Listo para Comenzar?
          </h2>
          <p class="text-gray-300 text-lg max-w-2xl mx-auto">
            Únete a miles de desarrolladores que ya están creando aplicaciones increíbles
          </p>
        </div>

        <div class="max-w-2xl mx-auto">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
            <div 
              v-for="(contacto, index) in informacionContacto" 
              :key="contacto.titulo"
              class="text-center p-6 bg-gray-800/50 backdrop-blur-sm rounded-lg hover:bg-gray-700/50 transition-all duration-500 hover:scale-105 animate-fade-in-up"
              :style="{ animationDelay: `${index * 0.2}s` }"
            >
              <UIcon :name="contacto.icono" class="text-3xl text-purple-400 mb-3 mx-auto animate-pulse" />
              <h3 class="text-white font-semibold mb-2">{{ contacto.titulo }}</h3>
              <p class="text-gray-300 text-sm">{{ contacto.descripcion }}</p>
            </div>
          </div>

          <div class="text-center animate-bounce-in">
            <UButton 
              size="xl" 
              class="bg-pink-200 px-12 py-4 text-lg shadow-2xl hover:shadow-purple-500/25 transform hover:scale-110 transition-all duration-500"

            >
              <UIcon name="i-heroicons-rocket-launch" class="mr-3 animate-bounce" />
              Comenzar Ahora
              <UIcon name="i-heroicons-sparkles" class="ml-3 animate-pulse" />
            </UButton>
          </div>
        </div>
      </UContainer>
    </section>

    <!-- Footer -->
    <footer class="py-12 border-t border-gray-800/50 backdrop-blur-sm">
      <UContainer>
        <div class="text-center space-y-4 animate-fade-in-up">
          <div class="flex items-center justify-center space-x-2 animate-bounce-in">
            <UIcon name="i-heroicons-rocket-launch" class="text-2xl text-primary animate-pulse" />
            <h3 class="text-xl font-bold text-white">DesarrolloTotal</h3>
          </div>
          
          <p class="text-gray-400">
            Construido con Nuxt 4, Nuxt UI y las mejores prácticas de desarrollo full-stack moderno
          </p>
          
          <div class="flex justify-center space-x-6">
            <UButton 
              icon="i-simple-icons-github" 
              variant="ghost" 
              color="gray"
              external
              to="https://github.com/CatalinaSchencke"
              class="hover:scale-125 transition-transform duration-300"
            />
            
          </div>
          
          <p class="text-sm text-gray-500 pt-4">
            © 2025 DesarrolloTotal. Creado con ❤️ para la comunidad de desarrolladores.
          </p>
        </div>
      </UContainer>
    </footer>


    <!-- Notificaciones Toast -->
    <UNotifications />
  </div>
</template>

<script setup>
// Meta tags para SEO
useHead({
  title: 'DesarrolloTotal - Domina el Desarrollo Web Moderno',
  meta: [
    {
      name: 'description',
      content: 'Aprende desarrollo full-stack con Nuxt 4, renderizado del lado del servidor, rutas API y componentes UI modernos.'
    }
  ]
})

// Datos reactivos
const mobileMenuOpen = ref(false)
const cargando = ref(false)
const enviando = ref(false)
const tiempoServidor = ref('')
const numeroAleatorio = ref(0)

const estadoFormulario = ref(null)

// Datos del formulario de contacto
const formulario = reactive({
  nombre: '',
  email: '',
  telefono: '',
  mensaje: ''
})

// Datos estáticos
const estadisticas = [
  { valor: '15K+', etiqueta: 'Estudiantes' },
  { valor: '75+', etiqueta: 'Cursos' },
  { valor: '99%', etiqueta: 'Satisfacción' },
  { valor: '24/7', etiqueta: 'Soporte' }
]

const caracteristicas = [
  {
    titulo: 'Renderizado del Servidor',
    descripcion: 'Construye aplicaciones rápidas y SEO-friendly con las poderosas capacidades SSR de Nuxt.',
    icono: 'i-heroicons-server'
  },
  {
    titulo: 'Rutas API',
    descripcion: 'Crea aplicaciones full-stack con rutas API integradas y funcionalidad del servidor.',
    icono: 'i-heroicons-code-bracket'
  },
  {
    titulo: 'Integración con Bases de Datos',
    descripcion: 'Conecta con bases de datos, maneja persistencia de datos y gestiona relaciones complejas.',
    icono: 'i-heroicons-circle-stack'
  },
  {
    titulo: 'Componentes UI Modernos',
    descripcion: 'Componentes hermosos y accesibles con Nuxt UI y Tailwind CSS.',
    icono: 'i-heroicons-sparkles'
  },
  {
    titulo: 'Soporte TypeScript',
    descripcion: 'Integración completa de TypeScript para mejor experiencia de desarrollo y calidad de código.',
    icono: 'i-heroicons-shield-check'
  },
  {
    titulo: 'Funciones en Tiempo Real',
    descripcion: 'Integración WebSocket, actualizaciones en vivo y sincronización de datos en tiempo real.',
    icono: 'i-heroicons-bolt'
  }
]

const informacionContacto = [
  {
    titulo: 'Email',
    descripcion: 'contacto@desarro.cl',
    icono: 'i-heroicons-envelope'
  },
  {
    titulo: 'Teléfono',
    descripcion: '+56 9 1234 5678',
    icono: 'i-heroicons-phone'
  },
  {
    titulo: 'Ubicación',
    descripcion: 'Valparaíso, Chile',
    icono: 'i-heroicons-map-pin'
  }
]


// Métodos
const toast = useToast()

const scrollTo = (elementId) => {
  mobileMenuOpen.value = false
  document.getElementById(elementId)?.scrollIntoView({ 
    behavior: 'smooth' 
  })
}


const obtenerDatos = async () => {
  cargando.value = true
  try {
    // Simular llamada a API con animación
    await new Promise(resolve => setTimeout(resolve, 1200))
    tiempoServidor.value = new Date().toLocaleString('es-CL')
    numeroAleatorio.value = Math.floor(Math.random() * 10000)
    
    toast.add({
      title: '¡Datos Actualizados!',
      description: 'Se obtuvieron nuevos datos del servidor exitosamente',
      color: 'green',
      timeout: 3000
    })
  } catch (error) {
    toast.add({
      title: 'Error',
      description: 'No se pudieron obtener los datos',
      color: 'red',
      timeout: 3000
    })
    console.error(error)
  } finally {
    cargando.value = false
  }
}

const enviarFormulario = async () => {
  enviando.value = true
  estadoFormulario.value = null
  
  try {
    // Simular envío de formulario
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // Simular éxito (siempre exitoso para este demo)
    estadoFormulario.value = {
      tipo: 'success',
      titulo: '¡Mensaje Enviado!',
      mensaje: `Gracias ${formulario.nombre}, hemos recibido tu mensaje. Te responderemos pronto a ${formulario.email}.`
    }
    
    toast.add({
      title: '¡Mensaje Enviado!',
      description: 'Te contactaremos pronto',
      color: 'green',
      timeout: 4000
    })
    
    // Limpiar formulario
    Object.assign(formulario, { nombre: '', email: '', telefono: '', mensaje: '' })
    
  } catch (error) {
    estadoFormulario.value = {
      tipo: 'error',
      titulo: 'Error al Enviar',
      mensaje: 'Hubo un error al enviar tu mensaje. Por favor intenta nuevamente.'
    }
        console.error(error)

  } finally {
    enviando.value = false
  }
}


// Inicializar datos al montar el componente
onMounted(() => {
  obtenerDatos()
  
  // Actualizar tiempo cada 30 segundos
  setInterval(() => {
    tiempoServidor.value = new Date().toLocaleString('es-CL')
  }, 30000)
})
</script>

<style scoped>
/* Animaciones personalizadas con Tailwind */
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in-down {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slide-in-left {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slide-in-right {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slide-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes bounce-in {
  0% {
    opacity: 0;
    transform: scale(0.3);
  }
  50% {
    transform: scale(1.05);
  }
  70% {
    transform: scale(0.9);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes bounce-x {
  0%, 100% {
    transform: translateX(0);
  }
  50% {
    transform: translateX(5px);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes pulse-slow {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.8;
  }
}

@keyframes spin-slow {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
}

.animate-fade-in-down {
  animation: fade-in-down 0.8s ease-out forwards;
}

.animate-slide-in-left {
  animation: slide-in-left 0.8s ease-out forwards;
}
</style>