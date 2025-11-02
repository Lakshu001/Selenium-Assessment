
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.safari.SafariDriver;

public class Browsers {
	
	public static void main (String [] args) {
		
		String browser = "chrome";

		WebDriver  wbd = null;
		
		if (browser.equalsIgnoreCase("chrome")) {
			wbd = new ChromeDriver ();
		}
		
		else if (browser.equalsIgnoreCase("firefox")) {
			wbd =  new FirefoxDriver ();
		}
		
		else if (browser.equalsIgnoreCase("safari")) {
			wbd =  new SafariDriver ();
		}	
		else {
			System.out.println("Invalid Browser  Name");
			
			System.exit (0);
		}	
		wbd.manage().window().maximize();
		wbd.get("https://www.google.com/");
		
		System.out.println("Browser opened Successfully!");
			
		wbd.quit();
		
		}	
}


import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class NavigateToHerokuapp {

	public static void main (String [] args) {
		
		
	 WebDriver wbd =  new ChromeDriver ();
	 
	 wbd.manage().window().maximize();
	 
	 wbd.get("https://the-internet.herokuapp.com/windows");
		
	 System.out.println("Navigated to the URL Successfully!!!");
	 
	 wbd.quit ();
		
	}
	
}




import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class ClickHere {

	public static void main (String[] args) {
		
		WebDriver wbd =  new ChromeDriver ();
		
		wbd.manage().window().maximize();
		
		wbd.get("https://the-internet.herokuapp.com/windows");
		
		System.out.println ("Navigated to the URL Successfully!");
		
		wbd.findElement(By.linkText("Click Here")).click();
		
		System.out.println("Clicked 'Click Here' link successfully!") ;
	
		 wbd.quit ();
	}
	
}



import java.util.Set;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class NewWindow {

	public static void main (String [] args) {
		
		WebDriver wbd =  new ChromeDriver ();
		
		wbd.manage().window().maximize();
		
		wbd.get("https://the-internet.herokuapp.com/windows");
		System.out.println("Navigated to the URL Successfully!");
		
		wbd.findElement(By.linkText("Click Here")).click();
		System.out.println("Clicked 'Click Here' successfully!");
		
		
		String mainwindow = wbd.getWindowHandle();
		
		Set<String> allWindow = wbd.getWindowHandles();
	
		for (String handle : allWindow) {
			if (!handle.equals(mainwindow)) {
				wbd.switchTo().window(handle);
			
			}
		}
		
		System.out.println("New Window Title : " + wbd.getTitle());
		
		wbd.quit();
		
		
	}
	
}


import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class NewWindowTab {

	
	public static void main (String []  args) {
		
		
		WebDriver wbd =  new ChromeDriver ();
		wbd.manage().window().maximize();
		
		wbd.get("https://the-internet.herokuapp.com/windows");
		System.out.println("Navigated to the URL Successfully!");
		
		wbd.findElement(By.linkText("Click Here")).click();
		System.out.println("Clicked 'Click Here' successfully!");
		
		
		String mainWindow  =  wbd.getWindowHandle();
		
		Set<String> allWindows = wbd.getWindowHandles();
		
		for (String handle : allWindows) {
			if (! handle.equals(mainWindow)) {
				
				wbd.switchTo().window(handle);
				
				System.out.println("Switched to the new window successfully!");
			}
		}
	
		String text  = wbd.findElement(By.xpath("//h3")).getText ();
		if (text.equals("New Window")) {
				System.out.println("Verification Passed: 'New Window' text is present!");
		
		}		
		else {
			System.out.println("Verification Failed");
			}
			wbd.quit();
		
	}	
}



import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class OriginalWindowActive {

	public static void main (String[] args) {
		
	
		WebDriver wbd =  new ChromeDriver();
		
		wbd.manage().window().maximize();
		wbd.get("https://the-internet.herokuapp.com/windows");
		System.out.println ("Navigated to the URL Successfully!");
		
		
		wbd.findElement(By.linkText("Click Here")).click();
		System.out.println("Clicked 'Click Here' Successfully!");
		
		String mainWindow = wbd.getWindowHandle();
		Set<String> allWindows = wbd.getWindowHandles();
		
		for (String handle : allWindows) {
			if (!handle.equals(mainWindow));{
				
				wbd.switchTo().window(handle);
				System.out.println("Switched to the window Successfully!");
				}
			}
		
		String text = wbd.findElement(By.xpath("//h3")).getText();
		
		if (text.equals("New Window")) {
				System.out.println("Verification Passed: 'New Window' text is present!");
			}
		else {
			System.out.println("Verification Failed!");
		}
		
		wbd.close();
		
		System.out.println ("New Tab Closed Successfully!");
		
		wbd.switchTo().window(mainWindow);
		System.out.println("Switched back to the main window");
		
		String currentTitle = wbd.getTitle();
		String currentURL = wbd.getCurrentUrl();
		
		if (currentURL.contains("https://the-internet.herokuapp.com/windows")) {
			System.out.println("Verification Passed: Original window is active!");
		}
		else {
			System.out.println("Verification Failed : Original Window not active");
		}
		wbd.quit();
		System.out.println("All Windows Closed Successfully!");
		
	}
}


import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class BrowserClosed {

	public static void main (String[] args) {
		
	
		WebDriver wbd =  new ChromeDriver();
		
		wbd.manage().window().maximize();
		wbd.get("https://the-internet.herokuapp.com/windows");
		System.out.println ("Navigated to the URL Successfully!");
		
		
		wbd.findElement(By.linkText("Click Here")).click();
		System.out.println("Clicked 'Click Here' Successfully!");
		
		String mainWindow = wbd.getWindowHandle();
		Set<String> allWindows = wbd.getWindowHandles();
		
		for (String handle : allWindows) {
			if (!handle.equals(mainWindow)){
				
				wbd.switchTo().window(handle);
				System.out.println("Switched to the window Successfully!");
				}
			}
		
		String text = wbd.findElement(By.xpath("//h3")).getText();
		
		if (text.equals("New Window")) {
				System.out.println("Verification Passed: 'New Window' text is present!");
			}
		else {
			System.out.println("Verification Failed!");
		}
		
		wbd.close();
		
		System.out.println ("New Tab Closed Successfully!");
		
		wbd.switchTo().window(mainWindow);
		System.out.println("Switched back to the main window");
		
		String currentTitle = wbd.getTitle();
		String currentURL = wbd.getCurrentUrl();
		
		if (currentURL.contains("https://the-internet.herokuapp.com/windows")) {
			System.out.println("Verification Passed: Original window is active!");
		}
		else {
			System.out.println("Verification Failed : Original Window not active");
		}
		wbd.quit();
		System.out.println("Browser instance closed successfully!");
		
	}
}






