graph LR
    %% Definición de Estilos para los bloques (done=verde, progress=amarillo, todo=rojo)
    classDef done fill:#a3e635,stroke:#4d7c0f,stroke-width:2px,color:#000;
    classDef progress fill:#fde047,stroke:#a16207,stroke-width:2px,color:#000;
    classDef todo fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#000;

    %% Bloques del Esquema de Áreas
    A[1.1 Gestión] :::todo
    B[1.2 Arquitectura] :::todo
    C[1.3 Núcleo Comensal] :::todo
    D[1.4 Sala y Cocina] :::todo
    E[1.5 Pagos y CFE] :::todo
    F[1.8 Calidad y Seg.] :::todo

    %% Flujo visual
    A --> B --> C
    C --> D
    C --> E
    B --> F