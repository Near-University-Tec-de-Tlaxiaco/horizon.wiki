 Para la codificación de Contrato se utilizó el lenguaje: AssemblyScript, la cual es un lenguaje de programación (a modo de “script”) que puede verse como un superconjunto de Javascript o una variante de Typescript, con tipos de datos estrictos y es útil para generar WebAssembly (wasm). WebAssembly es un nuevo tipo de código que puede ser ejecutado en navegadores modernos, y provee nuevas funcionalidades y mejoras en rendimiento. Está pensado para ser un objeto final de compilación para lenguajes de bajo nivel como C, C++, Rust, etc. Esto tiene enormes implicaciones para la plataforma web -- presenta un medio para ejecutar código escrito en múltiples lenguajes en la web, haciendo que una aplicación web, se ejecute casi a la misma velocidad de código nativo, algo que previamente no se podía hacer. Lo que lo hace una buen opcion es que no es necesario conocer como se crea código WebAssembly para usar sus ventajas. Los módulos de WebAssembly pueden importase en una aplicación web (o Node.js), exponiendo funciones de WebAssembly para ser usadas mediante Javascript. Los entornos de Javascript pueden usar WebAssembly para obtener grandes mejoras de rendimiento y nuevas funcionalidades y ser fácilmente disponibles por los desarrolladores Web.

![1](https://user-images.githubusercontent.com/72048090/173442946-cc79939a-d4ac-43c8-b29a-c6efce5a1107.png)

             ilustración 20. Codigo Model.ts (Parte 1)

![2](https://user-images.githubusercontent.com/72048090/173443236-ba0019f5-f78a-4485-a509-a397d0330573.png)

             ilustración 21. Codigo Model.ts (Parte 2)

![1655155787575](https://user-images.githubusercontent.com/72048090/173448888-1dc5ec5a-66d7-43fc-8d95-600c73875088.jpg)

             ilustración 22. Codigo Index.ts (Parte 1)

![1655155787603](https://user-images.githubusercontent.com/72048090/173448960-17999d66-c538-4a79-907a-d0986ab997c5.jpg)

             ilustración 23. Codigo Index.ts (Parte 2)

![1655155787588](https://user-images.githubusercontent.com/72048090/173449113-a98c3643-f6b6-4e37-a619-0b3271bdaab0.jpg)

             ilustración 24. Codigo Index.ts (Parte 3)

![1655155787560](https://user-images.githubusercontent.com/72048090/173449161-fcca1062-d2cc-4765-9378-e9656f9ff5b1.jpg)

             ilustración 25. Codigo Index.ts (Parte 4)