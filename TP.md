#  Exercice – Explication de code et utilisation des Hooks

## Partie 1 – Compréhension du code

Voici un code que vous devez **analyser et expliquer**, en vous appuyant sur le cours et la documentation de React.

---

```html
<!DOCTYPE html>
<html lang="fr">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>React – useEffect & useState</title>

  <!-- React, ReactDOM et Babel -->
  <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <!-- TailwindCSS -->
  <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-slate-900 text-white min-h-screen flex flex-col items-center justify-center p-4">
  <h1 class="text-3xl font-bold mb-6">Suivi de température</h1>
  <div id="root" class="w-full max-w-xl"></div>

  <script type="text/babel">
    const { useState, useEffect } = React;

    function Counter() {
      const [count, setCount] = useState(0);

      useEffect(() => {
        console.log("MONTAGE / MISE À JOUR :", count);

        // Fonction de nettoyage (appelée au démontage)
        return () => {
          console.log("NETTOYAGE :", count);
        };
      });

      return (
        <React.Fragment>
          <p>Compteur : {count}</p>
          <button
            onClick={() => setCount(count + 1)}
            className="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded mt-2"
          >
            +1
          </button>
        </React.Fragment>
      );
    }

    function App() {
      const [status, setStatus] = useState(true);

      return (
        <div className="bg-slate-800 p-4 rounded-xl shadow-lg">
          <button
            onClick={() => setStatus(!status)}
            className="bg-gray-600 hover:bg-gray-700 px-4 py-2 rounded mb-4"
          >
            Changer le statut
          </button>

          {status && <Counter />}
        </div>
      );
    }

    ReactDOM.createRoot(document.getElementById("root")).render(<App />);
  </script>
</body>
</html>
```

---

### ✏️ Travail demandé

1. **Expliquez le fonctionnement du code** :

   * Quel est le rôle de `useState` dans `Counter` et `App` ?
   réponse : useState dans counter créer et initialise count a 0 et dans App il créer et initialise le useState a True (booléns)
   * À quoi sert `useEffect` ici ? 
   réponse : UseEffect s'éxecute a chaque fois qu'il se met a jour et s'éxecute il affiche le console.log avec sa valeur et le return est un "nettoyage" qui s'éxécute a chaque mise a joour
   * Quand la fonction de nettoyage est-elle appelée ?
   réponse: la fonction de UseEffect est appeler quand elle s'éxécute avant chaque nouvel effet( avant d'afficher le console.log) Alors react va d'abord éxécuter le nettoyage de l'effet d'avant en affichant nettoyage :0 sinon elle est appeler dans Counter et est retiré du DOM quand on clique sur changer de statut quand il est sur False 
   * Que se passe-t-il quand on clique sur "Changer le statut" ?
   réponse : Quand on clique sur le button la fonction Setstatut enverse le booléns de True a false et donc le composznt counter disparait grace a la condition ou False a True et alors cela créer un nouveau composant counter dans le DOm qui est initialisé a 0
   * Quelle est la différence entre le **montage**, la **mise à jour**, et le **démontage** du composant `Counter` ?
   réponse : Le montage est le moment ou le composant Counter apparait pour la première fois dans le DOM
   La mise a jour survient chaque fois que l'utilisateur clique sur le bouton +1 ce qui modifie la valeur de count et déclenche un nouveau rendu 
   Le démontage se produit quand le composant est retiré du DOM, c'esta dire quand status repasse a false

2. Appuyez-vous sur les concepts vus en cours :

   * Le cycle de vie d'un composant fonctionnel.
   * Le comportement de `useEffect` à chaque rendu.

---

## Partie 2 – Exemple d'utilisation de `useReducer`

Donnez un **exemple simple** d'un composant React utilisant le hook `useReducer` pour gérer un compteur, `useReducer` est un super `useState`
Vous pouvez vous inspirer de ce modèle :

```jsx
import React, { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case 'Increment':
      return {count: state.count +1}
      case 'Decrement':
      return { count: state.count - 1 };
    case 'Reset':
      return { count: 0 };
    default:
      return state;
  }
}

export default function CounterReducer() {

  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div className="p-4 bg-slate-800 rounded-lg text-white">
      <p> Compteur : {state.count}</p>
      <button 
        onClick={() => dispatch({ type: 'Increment' })}> +1
      </button>
       <button 
        onClick={() => dispatch({ type: 'Decrement' })}> -1
      </button>
      <button 
        onClick={() => dispatch({ type: 'Reset' })}> Reset
      </button>
    
    </div>
  );
}
```
