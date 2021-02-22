## ¿Como cambio texto fijo en checkout? :brain:

Se recomienda no hacer cambios en el checkout, pero en caso de ser necesario una opción para cambiar texto fijo, como el tiempo de entrega, puede ser agregando en el CSS:

```
selector-a-cambiar{
    visibility:hidden;
}

selector-a-cambiar::after{
    visibility:visible;
    content:'Nuevo texto';
    float:left;
}
```

***
