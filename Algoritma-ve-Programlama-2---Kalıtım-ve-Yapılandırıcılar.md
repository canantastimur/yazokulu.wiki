
Bu örnekte Ogr isimli bir Abstract sınıf ve bu sınıfın içerisinde parametreli bir yapılandırıcı, set ve get metotlar, adSoyle() isimli bir metot ve bolum() isimli bir soyut metot tanımlanmıştır.

Ardından ise MatOgr ve FenOgr sınıfları abstract olan Ogr sınıftan türetilmiştir. Bu sebeple bolum() isimli soyut metot MatOgr ve FenOgr sınıflarında tanımlanıp içini doldurulması gerekmektedir.

BilgDestekli bir interface class oluşturulmuştur. Bu sınıfın içerisinde bilgisayardaYaz() ve bilgi(int a, int b) iki adet metot tanımlanmıştır. BilgDestekli interface sınıfı FenOgr isimli sınıfa implement edilmiştir. Bu sebeple FenOgr isimli sınıfımızda bilgisayardaYaz() ve bilgi(int a,int b) olan bu iki metot tanımlanarak bu metotların içi doldurulmak zorundadır.


package abstractSınıflar;


public abstract class Ogr {
    private String isim;
    private int no;
    
    public Ogr(String isim,int no){
        this.isim=isim;
        this.no=no;
    }
    
    public void setIsim(String isim){
        this.isim=isim;
    }
    
    public String getIsim(){
        return isim;
    }
    
    public void setNo(int no){
        this.no=no;
    }
    public int getNo(){
        return no;
    }
    
    public void adSoyle(){
        System.out.println("adım= "+isim);
    }
    
    public abstract void bolum();
    
}
------------------------------------------------------------------------------------------
 
package abstractSınıflar;

 
public class FenOgr extends Ogr implements BilgDestekli{

    public FenOgr(String isim, int no) {
        super(isim, no);
    }
    public void bil(){
        System.out.println("bildim fenogr");
    }
    
    @Override
    public void bolum(){
        System.out.println("bolum abstract metodu fenogr");
    }
    
    @Override
    public void bilgisayardaYaz(){
        System.out.println("yazdım fen ogr implement");
    }
    
    @Override
    public int bilgi(int a,int b){
        return a*b+b*2;
    }
    
}
------------------------------------------------------------------------------------------

package abstractSınıflar;

public class MatOgr extends Ogr{

    public MatOgr(String isim, int no) {
        super(isim, no);
    }
    
    public void hesapla(){
        System.out.println("hesapladım matogr");
    }
    
    @Override
    public void bolum(){
          System.out.println("bolum abstract metodu matogr");
    }
}
------------------------------------------------------------------------------------------
 
package abstractSınıflar;
 
public interface BilgDestekli {
    
    public void bilgisayardaYaz();
    public int bilgi(int a,int b);
}
------------------------------------------------------------------------------------------

package abstractSınıflar;

public class OgrDene {
    public static void main(String[] args) {
       // Ogr ogr1=new Ogr("canan", 15) ; // oluşturulamaz hata verir abstractlar nesne oluşturulamaz
        Ogr ogr1=new FenOgr("canan", 15) ; 
        Ogr ogr2=new MatOgr("ali", 16);
        
        ogr1.adSoyle();
        ogr2.adSoyle();
        
        ((FenOgr)ogr1).bil();
        ((MatOgr)ogr2).hesapla();
        
        ogr1.bolum();
        ogr2.bolum();
        
        ((FenOgr)ogr1).bilgisayardaYaz();
       int sayi= ((FenOgr)ogr1).bilgi(3,5);    
        System.out.println("sayim "+sayi);
    }
}




YAPILANDIRICILAR 
Bu örnekte ise 4 adet sınıfımız bulunmaktadır. Bu sınıflardan ilki Peynir sınıfımız bu sınıfın parametreli bir yapılandırıcısı bulunmaktadır. Tabak isimli sınıfımızda ise yine parametreli yapılandırıcı bulunmaktadır ve ayrıca static ve static olmayan iki ayrı nesne oluşturulmuştur. Catal isimli sınıfta ise parametreli yapılandırıcı bulunmaktadır. Son sınıfımızda ise static ve static olmayan nesneler, yapılandırıcı ve normal bir metot bulunmaktadır. 
Bu örneğimizde dikkat edilecek nokta ise nesnelerin hangi sırada çalışacağıdır.
Çalışma sırası ise önce static olan nesneler sonra normal nesneler sonra ise yapılandırıcı metotlar en son ise normal metotlarımız çalıştırılmaktadır.
Aşağıdaki örneği çalıştırarak nasıl bir sıralama ile çalıştığını daha net görebilirsiniz :)

class Peynir {
  public Peynir(int i, String tur) {
  System.out.println("Peynir ("+i+") -->" + tur);
  }
}
 
class Tabak {
  public Tabak(int i, String tur) {
      System.out.println("Tabak ("+i+") -->" + tur);
  }
  static Peynir p1 = new Peynir(1,"statik alan");
  Peynir p2 = new Peynir(2,"statik-olmayan alan");
} 
 
class Catal {
  public Catal(int i , String tur) {
      System.out.println("Catal ("+i+") --> " + tur);
  }
}
 
public class Kahvalti {
  static Catal c1 = new Catal(1,"statik alan");    // dikkat!
 
  public Kahvalti() {
      System.out.println("Kahvalti() yapilandirici");
  }
 
  Tabak t1 = new Tabak(1,"statik-olmayan alan");   // dikkat!
 
  public void islemTamam() {
      System.out.println("Islem tamam"); 
  }
 
  static Catal c2 = new Catal(2,"statik alan");   // dikkat!
 
  public static void main (String args[] ) throws Exception {
      Kahvalti d = new Kahvalti();
      d.islemTamam();
  }
 
  static Tabak t4 = new Tabak(4,"statik alan");    // dikkat!
  static Tabak t5 = new Tabak(5,"statik alan");    // dikkat!
}
 




