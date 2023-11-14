En este caso, probaremos como alguien del personal que tiene el cargo de médico imagenólogo que al entrar al software puede visualizar una tabla donde están todas las horas que se le fueron asignadas. A primera vista puede ver el Rut, nombre, apellido, tipo de examen y hora de atención de los pacientes, además de un botón llamado información, el cual al presionarlo despliega información más detallada del paciente seleccionado, donde se puede encontrar información sobre antecedentes u otros exámenes que el individuo realizó anteriormente en el hospital. También en la parte de arriba de la tabla se encuentra una barra de búsqueda que recibe como input el nombre del paciente y mediante el botón llamar, se le envía una notificación a la recepcionista para avisarle que debe lo debe hacer pasar.

Para el uso de este programa primero debe tener el framework de stack-mern instalados, pasa así poder tener instalado los componentes básicos de react y node, para así poder tener los elementos básicos de react ya preparados. Luego de eso dentro de la carpeta client/src se cambia el código que se tiene dentro del archivo App.js por el que esta en la parte de abajo y lo guardamos , por ultimo en la terminal nos ponemos en la carpeta client y ejecutamos el comando "npm start" para subir la pagina y así podemos ver que el archivo ya esta funcionando.

Vista de la página:
![image](https://github.com/Nachops/INF236P201G15/assets/144069721/24b4b332-2c6e-419a-a825-f894d5f1abb0)

Código utilizado para el prototipo:

```javascript
import './App.css';
import "bootstrap/dist/css/bootstrap.min.css";
import react, {useState} from 'react';


function App() {
  const [updated, setupdated]= useState()
  const [text, setText] = useState()
  const textOnChange = (event) =>{
    setText(event.target.value)
  }
  const buttonOnClick = (event) =>{
    setupdated("se pide que el paciente "+text+" que pase a la sala junto al doctor")
  }

  return (
    <div className="App">
      <header className="App-header">
        <input type="text" placeholder='ingresar nombre' className='form-control' value={text} onChange={textOnChange}/><button onClick={buttonOnClick}>llamar</button>
        <p>{updated}</p>
        <table className="table table-bordered ">
          <thead>
            <tr>
              <th>Rut</th>
              <th>Nombre</th>
              <th>Apellido</th>
              <th>Examen</th>
              <th>hora de atencion</th>
              <th>informacion</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th>21131567-9</th>
              <th>Cristobal</th>
              <th>Guerrero</th>
              <th>scanner</th>
              <th>9:30</th>
              <button>informacion</button>
            </tr>
              <th>12567889-1</th>
              <th>Eduardo</th>
              <th>Garrido</th>
              <th>radiografia</th>
              <th>11:30</th>
              <button>informacion</button>
          </tbody>
        </table>
      </header>
    </div>
  );
}

export default App;
```

Para la consulta mostrada en la imagen tabla de datos, tenemos el siguiente codigo que muestra la consulta a la base de datos.

```javascript

const ObtenerDatos = async () => {
    try {
        const resultado = await fichas.find({
            especialidad:"Imagenologia"
        });

        // No necesitas usar toArray si el resultado ya es un array
        const estructura = resultado.map(item => ({
            Rut: arreglo.especialidad,
            Examen: arreglo.tipo_examen,
            Hora: arreglo.hora
        }));

        estructura.forEach(item => {
            console.log(item.Rut);
            console.log(item.Examen);
            console.log(item.Hora);

        });
    } catch (error) {
        console.error("Error al obtener datos:", error);
    }
};

ObtenerDatos()

```
