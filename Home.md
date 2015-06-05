<pe>
<code>

public class ProbarArreglos {

int x[]={1,45,-12,7};

int y[]= new int[3];
y[0]=34;
y[1]=12;
y[2]=45;

int z[]=new int[]{3,-12,9};
string hola="hola";

for(int i=0;i<x.length;i++){
System.out.println("este elemento tiene valor de: "+x[i]);
}


ciclo for mejorado nueva versión de java 

for(int m:x){
system.out.println("Este elemento tiene un valor de "+m);
}
}

byte []algo= hola.getBytes();

for(byte b:algo){
System.out.prinln(b);
}

hacer casting forzado 

byte []algo= hola.getBytes();
for(byte b:algo){
System.out.prinln((char)b);
}










