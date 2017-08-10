Java 3.Hafta Ödevleri

1)	Matematik sinifi ornegi
a)	Sınıfa ait pi sabiti olsun
b)	Tamsayi ve rasyonel taban için iki tane adaş kuvvetAl() metotu tanımlansın
c)	daireAlaniHesapla metodu pi*r*r ile alani hesaplasin, ancak pi için sinifta tanımlanan sabit tanımlanan pi’yi kullansın ve r^2 işlemi yapmak için yine this anahtar sözcüğü ile kuvvetAl metodunu çağırsın


class Matematik {
    final double pi=3.14159; // Pi sayimizi sabit yaptik
    
    double daireAlaniHesapla(double r){
        return this.pi*this.kuvvetAl(r,2); //Bu metottan digerini cagirdik
    }
    double kuvvetAl(double a, int b){ //pow fonksiyonunu yazdik
        double c=1.;
        for(int i=1;i<=b;i++) c=c*a;
        return c;
    }

    int kuvvetAl(int a, int b){ //pow fonksiyonunu yazdik
        int c=1;
        for(int i=1;i<=b;i++) c=c*a;
        return c;
    }
}

public class HelloWorld{

     public static void main(String []args){
        Matematik m = new Matematik();
        System.out.println("Kuvvet ornegi="+m.kuvvetAl(2,5));  // Adas metot tam sayi taban icin
        System.out.println("Kuvvet ornegi="+m.kuvvetAl(2.3,5));  // Adas metot rasyonel taban icin
        System.out.println("Daire ornegi="+m.daireAlaniHesapla(2.43));  // Daire alani ornegi

     }
}





2)	Faktöriyel hesaplama için nesne tabanlı program tasarımı
a)	Hesaplanacak sayiyi yapılandırıcı ile gönderelim
b)	Yapılandırıcı ile sayı gönderilmemiş ise 1 olarak kabul etsin ve manuel olarak sonucu yazdıralım
c)	Yapılandırıcı ile değer gönderilmiş ise hesapla() metodunu cagirsin, hesaplasın ve yazdirsin

class Faktoriyel {
    int f,sonuc;
    Faktoriyel(){
        this.f=this.sonuc=1;
    }
    Faktoriyel(int f){
        this.f=f;
        this.hesapla();  //yapilandirici cagirdi metotu
    }
    void hesapla(){
        this.sonuc=1;
        for(int i=1;i<=this.f;i++) this.sonuc=this.sonuc*i;
        System.out.println("sonuc="+this.sonuc);
    }
    
}

public class HelloWorld{

     public static void main(String []args){
        Faktoriyel f1=new Faktoriyel();
        System.out.println("Bos yapilandirici ile="+f1.sonuc);   
        
        Faktoriyel f2=new Faktoriyel(5); //Dikkat sadece objeyi olusturduk
     }
}













3)	Sayisal Loto: 1-49 arası 6 rakamdan kaç tanesini tuttuğunu bulan buna göre ikramiye veren nesne tabanlı program
a)	İkramiye ve amorti miktarı yapılandırıcı metot tarafından random belirlenecek
b)	rakamlariTuttur metotu sisteme 6 tane 1-49 arasında rakam tutturacak
c)	int[] tahminler={1,2,3,4,5,6}; gibi kendi tahminimiz olan 6 sayı belirleyecez
d)	tahminleriAl(tahminler) metodu ile nesneye kendi tahminlerimizi gönderecez
e)	rakamlariYaz() metodu hem sistemin tuttuğu hemde bizim tahmin ettiklerimizi yazacak
f)	ikramiyeYazdir() metodu kaç tahmin tuttuğunu ve tutan tahmin sayısına göre ikramiye verecek, 6 tam, 5 yarım, 4 çeyrek, 3 amorti, 2-1-0 da ödül yok

import java.util.Random;
 class SayisalLoto{
    int ikramiye;
    int amorti;
    int[] rakamlar= new int[6];
    int[] tahminler =new int[6];
    Random rand=new Random();
    
    SayisalLoto(){
        System.out.println("6 adet sayidan \n 6=> tam ikramiye \n 5=>yarim ikramiye\n 4=> ceyrek ikramiye \n 3=> amorti\n diger durumlarda ikramiye yok");
        this.ikramiye=rand.nextInt(100000); //ikramiye miktari
        this.amorti=50; //amorti miktari
    }
    
    void rakamlariTuttur(){
        for(int i=0;i<6;i++) this.rakamlar[i]=rand.nextInt(49)+1;
    }
    void rakamlariYaz(){
        System.out.print("Sistem tarafindan tutulanlar =>");
        for(int i=0;i<6;i++) System.out.print(" "+this.rakamlar[i]);
        System.out.print("\n Sizin tahminleriniz =>");
        for(int i=0;i<6;i++) System.out.print(" "+this.tahminler[i]);
    }

    void tahminleriAl(int[] temp){
        for(int i=0;i<6;i++) tahminler[i]=temp[i];
    }

    void ikramiyeYazdir(){
        int tutan=0;
        for(int i=0;i<6;i++) 
         for (int j=0;j<6;j++)
          if (this.rakamlar[i]==this.tahminler[j]) tutan++;
        System.out.println("\n\n");
        switch (tutan) {
            case 6: 
                System.out.println("\n"+tutan+" tahmininiz tuttugu icin ikramiye="+this.ikramiye+" kazandiniz");
                break;
            case 5: 
                System.out.println("\n"+tutan+" tahmininiz tuttugu icin ikramiye="+this.ikramiye/2+" kazandiniz");
                break;
            case 4: 
                System.out.println("\n"+tutan+" tahmininiz tuttugu icin ikramiye="+this.ikramiye/4+" kazandiniz");
                break;
            case 3: 
                System.out.println("\n"+tutan+" tahmininiz tuttugu icin amorti="+this.amorti+" kazandiniz");
                break;
            case 2: 
                System.out.println("\n"+tutan+" tahmininiz tuttu odul yok");
                break;
            case 1: 
                System.out.println("\n"+tutan+"tahmininiz tuttu odul yok");
                break;
            default:
                System.out.println("hic yok, tekrar dene");
        }
    }
    
}

public class HelloWorld{

     public static void main(String []args){
        SayisalLoto obj = new SayisalLoto();
        obj.rakamlariTuttur();
        int[] tahminler={1,2,3,4,5,6};
        obj.tahminleriAl(tahminler);
        obj.rakamlariYaz();
        obj.ikramiyeYazdir();
     }
}



