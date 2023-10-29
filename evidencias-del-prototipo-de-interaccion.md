En este caso usaremos a un persona del personal que tiene el cargo de doctor de imagenología que al entrar al software puede apreciar que tiene una tabla donde están todas las horas que se le fueron asignadas , donde a primera vista puede ver su Rut , nombre , apellido , tipo de examen , hora de atención y una sección que se llama información que es un botón donde se al presionarlo se puede ver con mas detalles la información del paciente seleccionado, donde se puede encontrar información sobre antecedentes u otros exámenes que el individuo se realizo anteriormente.

También en la parte de arriba de la tabla se encuentra un input que recibe el nombre del paciente el cual debe ser llamado para que pase a la sala correspondiente para que el doctor pueda atenderlo y realizarle el examen correspondiente. el mensaje debería ser recibido por la recepcionista para que ella le avise al paciente.

vista de la pagina:
![image](https://github.com/Nachops/INF236P201G15/assets/144069721/24b4b332-2c6e-419a-a825-f894d5f1abb0)

código utilizado para la el prototipo:
'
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
'

```
function test() {
  console.log("notice the blank line before this function?");
}
```