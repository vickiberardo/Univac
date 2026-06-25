<<template>
  <div class="container">

    <div class="left-panel">

      <div class="brand">
<div class="footer-links">
  <a
    href="https://clustersanfrancisco.com.ar/"
    target="_blank"
  >
    Acerca de UNIVAC
  </a>
</div>
  <h1>UNIVAC ERP</h1>

  <h2>Gestión Empresarial Inteligente</h2>

  <p>
    Plataforma integral para la administración
    y control de procesos empresariales.
  </p>

   </div>

    </div>

    <div class="right-panel">

      <div class="login-card">

        <h3>Iniciar Sesión</h3>

        <p class="welcome">
          Ingrese sus credenciales para continuar
        </p>

        <form @submit.prevent="login">

          <div class="form-group">
            <label>N° Documento</label>
            <input
              v-model="documento"
              type="text"
              placeholder="Ingrese su documento"
            >
          </div>

          <div class="form-group">
            <label>Usuario</label>
            <input
              v-model="usuario"
              type="text"
              placeholder="Ingrese su usuario"
            >
          </div>

          <div class="form-group">
            <label>Contraseña</label>
            <input
              v-model="clave"
              type="password"
              placeholder="Ingrese su contraseña"
            >
          </div>

          <button type="submit">
            Acceder al Sistema
          </button>

          <div
            v-if="mensaje"
            class="mensaje"
            :class="tipoMensaje"
          >
            {{ mensaje }}
          </div>

        </form>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const documento = ref('')
const usuario = ref('')
const clave = ref('')

const mensaje = ref('')
const tipoMensaje = ref('')

const login = () => {

  if (!documento.value.trim()) {
    mensaje.value = 'Debe ingresar el número de documento.'
    tipoMensaje.value = 'error'
    return
  }

  if (!usuario.value.trim()) {
    mensaje.value = 'Debe ingresar el usuario.'
    tipoMensaje.value = 'error'
    return
  }

  if (!clave.value.trim()) {
    mensaje.value = 'Debe ingresar la contraseña.'
    tipoMensaje.value = 'error'
    return
  }

  if (
    documento.value === '12345678' &&
    usuario.value === 'admin' &&
    clave.value === '1234'
  ) {

    mensaje.value = 'Acceso concedido. Bienvenido al sistema.'
    tipoMensaje.value = 'success'

  } else {

    mensaje.value = 'Acceso denegado. Usuario o contraseña incorrectos.'
    tipoMensaje.value = 'error'

  }

}
</script>

<style scoped>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.container{
  min-height:100vh;
  display:flex;
  background:#f8fafc;
}

.left-panel{
  flex:1;
  background:linear-gradient(
    180deg,
    #0b4a84 0%,
    #0a3b6b 100%
  );

  display:flex;
  justify-content:center;
  align-items:center;
  padding:80px;
}

.brand{
  max-width:550px;
  color:white;
}

.brand a{
  display:inline-block;
  margin-bottom:50px;

  color:#dbeafe;
  text-decoration:none;

  font-size:14px;
  font-weight:500;
}

.brand a:hover{
  text-decoration:underline;
}

.brand h1{
  font-size:64px;
  font-weight:700;
  letter-spacing:-2px;
  margin-bottom:20px;
}

.brand h2{
  font-size:34px;
  font-weight:300;
  margin-bottom:30px;
  color:#e2e8f0;
}

.brand p{
  font-size:18px;
  line-height:1.8;
  color:#cbd5e1;
}

.right-panel{
  width:700px;

  display:flex;
  justify-content:center;
  align-items:center;

  padding:60px;
}

.login-card{
  width:100%;
  max-width:520px;

  background:white;

  border-radius:20px;

  padding:50px;

  border:1px solid #e2e8f0;

  box-shadow:
  0 10px 25px rgba(0,0,0,.05);
}

.login-card h3{
  color:#0b4a84;

  font-size:40px;

  font-weight:700;

  margin-bottom:10px;
}

.welcome{
  color:#64748b;
  margin-bottom:35px;
  font-size:16px;
}

.form-group{
  margin-bottom:22px;
}

.form-group label{
  display:block;

  margin-bottom:8px;

  color:#334155;

  font-size:15px;

  font-weight:600;
}

.form-group input{
  width:100%;

  padding:15px 18px;

  border:1px solid #cbd5e1;

  border-radius:10px;

  font-size:15px;

  transition:.3s;
}

.form-group input:focus{
  outline:none;

  border-color:#0b4a84;

  box-shadow:
  0 0 0 3px rgba(11,74,132,.1);
}

button{
  width:100%;

  padding:16px;

  border:none;

  border-radius:10px;

  background:#0b4a84;

  color:white;

  font-size:16px;

  font-weight:600;

  cursor:pointer;

  transition:.3s;
}

button:hover{
  background:#08345d;
}

.mensaje{
  margin-top:20px;

  padding:14px;

  border-radius:8px;

  font-size:14px;

  text-align:center;
}

.success{
  background:#ecfdf5;
  color:#15803d;
  border:1px solid #bbf7d0;
}

.error{
  background:#fef2f2;
  color:#dc2626;
  border:1px solid #fecaca;
}

@media(max-width:1200px){

  .container{
    flex-direction:column;
  }

  .left-panel{
    min-height:300px;
  }

  .right-panel{
    width:100%;
  }

}
</style>