### Beperkingen

Ik heb meerdere opdrachten zelf gedaan om mijn beperkingen aantepakken en daar ben ik nogsteeds mee bezig!

**Technische kant:**

Hygraph data implementeren:

<img width="400" alt="Screenshot 2024-01-18 at 10 28 21" src="https://github.com/Marwaxhello/back-to-static-site-generation/assets/112861555/4e80292c-061a-4174-b67e-36e9c31a613c">


```html
 <article class="category">
   <p>{@html category.content.html}</p>
 </article>
```
### GraphQL

```js
import { gql } from "graphql-request";
import { hygraph } from "$lib/utils/hygraph.js";

export async function load() {
  let query = gql`
        query VisualThinking {
      categories(first: 10) {
        title
        knowledgeClip {
          url
        }
        content {
          html
        }
      }
    }

    `;

  return await hygraph.request(query);
}
```
```js
<script>
  import Header from "$lib/molecules/header.svelte";
import Kennisclips from "$lib/organisms/kennisclips.svelte";
import Footer from "$lib/molecules/footer.svelte";

    export let data
</script>

<Header />
<Kennisclips data={data}/>
<Footer />
```

### Creative coding ballenbak JS:

Hier heb ik een ballenbak gemaakt waar ballen zweeven in je scherm en dit heb ik in js gemaakt.

```js
<script>

  /* MAGIC SPARKLES */

  import { onMount } from "svelte";

  let stars = [];

  const rand = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;

  const animate = (star) => {
    star.style.setProperty("--star-left", `${rand(-10, 100)}%`);
    star.style.setProperty("--star-top", `${rand(-40, 80)}%`);

    star.style.animation = "none";
    star.offsetHeight;
    star.style.animation = "";
  };

  // Simulate the creation of stars
  onMount(() => {
    stars = Array.from(document.getElementsByClassName("magic-star"));

    stars.forEach((star, index) => {
      setTimeout(
        () => {
          animate(star);
          setInterval(() => animate(star), 1000);
        },
        index * (1000 / 3)
      );
    });
  });
```

### Project board:
Tijdens onze taken verdeling neem ik altijd opdrachten waar ik beperkingen mee heb zodat ik kan oefenen.

https://github.com/users/kosterm14/projects/7?pane=issue&itemId=49680105


### Conclusie
Het valt me op dat ik vaak zeg dat ik technisch niet sterk ben, maar ik besef altijd dat ik mezelf onderschat. Als tweedejaars front-end ontwikkelaar realiseer ik me dat ik eigenlijk al veel kan. Ik ben trots op mijn vooruitgang en ik blijf elke sprint werken aan het verbeteren van mijn zwakke punten en het optimaal benutten van mijn sterke punten. Ik ga vol vertrouwen door met mijn ontwikkeling.