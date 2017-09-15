# Apresentação

A idéia inicial era criar um componente para MVC .Net que leria todas "Controllers" - estando elas dentro de uma "Area" ou não - e então retornaria um html para um Menu e para o Breadcrumb.

No entanto, apenas a funcionalidade para geração de um breadcrumb foi finalizada, tendo esse código, ainda, alguns vestígios para ser utilizado também na criação de Menu.

# Instalação

Na solution, caminho Components / SimpleSiteMapController, os arquivos abaixo contém a lógica que gera a trilha:

- SimpleSiteMapController.cs
- SimpleSiteMapControllerAttribute.cs
- SimpleSiteMapControllerConfiguration.cs

No mesmo diretório, há mais dois arquivos:

a) BreadcrumbHelper.cs - Utilizado para do HTML de saída (Você pode alterar esse arquivo tranquilamente. Hoje eu retorno um li dentro de um ol com a classe breadcrumb)

b) SimpleSiteMapControllerContainer.cs - Utilizado para verificar se todos os links estão corretos. 

## Inicialização

a) Em "Views / Shared / _Breadcrumb.cshtml" está uma Partial View que chama o helper que irá montar o html da trilha (O Helper pode ser utilizado em qualquer lugar).

b) No "Global.asax", deve-se inicializar o Container:
```csharp
(...)
SimpleSiteMapControllerContainer.Start();
(...)
```

## Uso

Há diversos exemplos de uso no código. Seguem trechos:

**HomeController**
```csharp
    public class HomeController : Controller
    {
        [SimpleSiteMapController("Início")]
        public ActionResult Index()
        {
            return View();
        }

        [SimpleSiteMapController("Parent - 1")]
        public ActionResult Parent1()
        {
            return View();
        }


        [SimpleSiteMapController("Parent - 2")]
        public ActionResult Parent2()
        {
            return View();
        }

        [SimpleSiteMapController("I'm the Brother", "Home", "Parent2")]
        public ActionResult BrotherOfParent2()
        {
            return View();
        }
    }
```

**Children2Controller** - Area / Children / Controllers
```csharp
    public class Children2Controller : Controller
    {
        // GET: Children/Children2
        [SimpleSiteMapController("Children - 2", "Home", "Parent2")]
        public ActionResult Index()
        {
            return View();
        }
    }
```
