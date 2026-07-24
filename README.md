# Ejercicio-4.4
package Profesores;

public class Profesor {

    protected void imprimir() {
        System.out.println("Es un profesor.");
    }
}
package Profesores;

public class ProfesorTitular extends Profesor {

    @Override
    protected void imprimir() {
        System.out.println("Es un profesor titular.");
    }
}
package Profesores;

public class Prueba {

    public static void main(String[] args) {

        Profesor profesor1 = new ProfesorTitular();

        profesor1.imprimir();
    }
}
