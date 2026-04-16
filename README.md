# QuickSort-y-mergesort

MAIN
public class Main {

    public static void main(String[] args) {

        int[] datos = {8, 3, 5, 2, 9, 1, 7};

        Arreglo arreglo = new Arreglo(datos);

        System.out.println("Arreglo original:");
        arreglo.mostrar();

        // QuickSort
        QuickSort qs = new QuickSort(arreglo);
        qs.ordenar();
        System.out.println("QuickSort:");
        arreglo.mostrar();
        
        arreglo.setDatos(datos);

        // MergeSort
        MergeSort ms = new MergeSort(arreglo);
        ms.ordenar();
        System.out.println("MergeSort:");
        arreglo.mostrar();
    }
}

arreglo.java
public class Arreglo {

    private int[] datos;

    public Arreglo(int[] datos) {
        this.datos = datos.clone();
    }

    public int[] getDatos() {
        return datos;
    }

    public void setDatos(int[] datos) {
        this.datos = datos.clone();
    }

    public void mostrar() {
        System.out.print("[ ");
        for (int i : datos) {
            System.out.print(i + " ");
        }
        System.out.println("]");
    }
}

quicksort

public class QuickSort {

    private Arreglo arreglo;

    public QuickSort(Arreglo arreglo) {
        this.arreglo = arreglo;
    }

    public void ordenar() {
        quickSortRec(arreglo.getDatos(), 0, arreglo.getDatos().length - 1);
    }

    private void quickSortRec(int[] arr, int inicio, int fin) {
        if (inicio < fin) {
            int pivote = particion(arr, inicio, fin);
            quickSortRec(arr, inicio, pivote - 1);
            quickSortRec(arr, pivote + 1, fin);
        }
    }

    private int particion(int[] arr, int inicio, int fin) {
        int pivote = arr[fin];
        int i = inicio - 1;

        for (int j = inicio; j < fin; j++) {
            if (arr[j] < pivote) {
                i++;
                intercambiar(arr, i, j);
            }
        }

        intercambiar(arr, i + 1, fin);
        return i + 1;
    }

    private void intercambiar(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}

mergesort

public class MergeSort {

    private Arreglo arreglo;

    public MergeSort(Arreglo arreglo) {
        this.arreglo = arreglo;
    }

    public void ordenar() {
        mergeSortRec(arreglo.getDatos(), 0, arreglo.getDatos().length - 1);
    }

    private void mergeSortRec(int[] arr, int inicio, int fin) {
        if (inicio < fin) {
            int medio = (inicio + fin) / 2;

            mergeSortRec(arr, inicio, medio);
            mergeSortRec(arr, medio + 1, fin);

            merge(arr, inicio, medio, fin);
        }
    }

    private void merge(int[] arr, int inicio, int medio, int fin) {
        int n1 = medio - inicio + 1;
        int n2 = fin - medio;

        int[] izquierda = new int[n1];
        int[] derecha = new int[n2];

        for (int i = 0; i < n1; i++)
            izquierda[i] = arr[inicio + i];

        for (int j = 0; j < n2; j++)
            derecha[j] = arr[medio + 1 + j];

        int i = 0, j = 0, k = inicio;

        while (i < n1 && j < n2) {
            if (izquierda[i] <= derecha[j]) {
                arr[k++] = izquierda[i++];
            } else {
                arr[k++] = derecha[j++];
            }
        }

        while (i < n1) {
            arr[k++] = izquierda[i++];
        }

        while (j < n2) {
            arr[k++] = derecha[j++];
        }
    }
}
