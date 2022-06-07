## ¿Qué es DML?

DML es un lenguaje especializado de manipulación de datos, se conoce como Device Modelling Language en inglés (DML), este es un lenguaje comparable al C, enfocado en el uso de creación de dispositivos por medio de la herramienta Simics.    
DML esta diseñado para facilitar el modelaje de dispositivos y remover muchos de los problemas de constante repetición y error en comparación a un dispositivo creado en C, por ejemplo.
Este tambien permite la creación de nuevos comandos.


La estructura de DML es muy similar a la de C, DML diferencia entre contexto de objeto y contexto de C, por ejemplo, algunos comandos de C como _register, signed_ y _unsigned_ son usables como identificadores en algunos contextos, mientras _bank_, _event_ y _data_ se pueden usar en todos los contextos.   

 DML usa un sistema de módulos, donde un _module_ es cualquier archivo fuente que se puede utilizar usando _import._
 DML permite la combinación e incluso la creación de módulos para crear el dispositivo deseado.


