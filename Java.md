```java
import static java.lang.System.out;
import java.io.*;
import java.util.*;
public static void main(String[] args) {

		out.println("Please type in the filename for reading.");
		Scanner sc = new Scanner(System.in);
		String str_filename = sc.nextLine(); 
		try {
			FileReader FileF = new FileReader("a1.txt");
			BufferedReader FileB = new BufferedReader(FileF);
			String line_i;
			while ((line_i = FileB.readLine()) != null)
			{
				out.println(line_i);
			}
			FileB.close();
			FileF.close();
			}
if (i>=):
{}
		catch (Exception e) 
		{
			System.out.print(e.getMessage());
		}
		out.println("Finish reading");

```