## Simple Ionic Application

### Team Lab Details:
* **Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE**
* **Claude Aloumon https://github.com/aloumon/CS5551-ASE**

### Requirements:
Create a simple ionic application using any of the ionic templates<br>_
_[tabs, sidemenu] and Make changes to the template to display_
<br><br>**1. Login and Registration Activities.**
<br>The application must have a sign up and login activities.
<br><br>**2. A Main page.**
<br>The Page should be Mashup of at least Two Web Services.
<br>One of them should be from the list of knowledge/Machine learning/AI services.
<br><br>**3. Testing.**
<br>Write at least 3-unit test cases related to your application.
<br>Deploy the application to android device/ web/ ionic lab.


### Workflow:
1. install ionic lab.
2. create app with ionic lab.
3. Login and Registration Activities.
4. create more pages with ionic lab.
5. Redesign the Main page.
6. Testing the app login and pages.
7. Run the app and take screenshots.
8. Finally, created wiki report & and record YouTube video.

## Part 1: Login and Registration Activities.
Login & Signup page<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_4/screenshots/P1Login_Signup.png)
<br>Login page<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_4/screenshots/P2login.png)

## Part 2: A Main page.
<br>Empty home page (main page or tab 2)<br>
<br>No Activities yet<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_4/screenshots/P3home.png)

## Part 3: Testing.
<br>Look up for item<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_4/screenshots/P4home.png)
<br>Show more info in this item<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_4/screenshots/P5home.png)

### Implementation
1. In [ 2nd picture ] you will see the price from walmart lab & Google Cloud Vision using API.
<br>The another price api we using for product, it will gives the product price info when you type some word of the product name.
2. In [ 3rd picture ]The another price api we using for product, it will gives the product price info when you type some word of the product name.
3. Now, the code for API request part<br>
<pre>searchapiItems(apiItemsName) {
    var url = 'http://api.walmartlabs.com/v1/search?apiKey=vwtzj6yrpv53yrp62squshbm&lsPublisherId={Your%20LinkShare%20Publisher%20Id}&query='+encodeURI(apiItemsName);
    this.data = this.http.get(url).map(ite => (<any>ite));
    var response = this.data;
    return response; }</pre>
4. For the testing part.<br>
<pre>import { async, TestBed } from "@angular/core/testing";
import { IonicModule, Platform } from "ionic-angular";
import { StatusBar } from "@ionic-native/status-bar";
import { SplashScreen } from "@ionic-native/splash-screen";
import { StatusBarMock, SplashScreenMock, PlatformMock } from "ionic-mocks-jest";
import { MyApp } from "./app.component";
import { Settings } from "../providers";
export class SettingsServiceStub{
	public get(key: any): any {
		Observable.of(key);	} }
describe("MyApp Component", () => {
  let fixture;
  let component;
  beforeEach(
    async(() => {
      TestBed.configureTestingModule({
        declarations: [MyApp],
        imports: [IonicModule.forRoot(MyApp),     ],
        providers: [
          { provide: StatusBar,  useFactory: () => StatusBarMock.instance() },
          { provide: SplashScreen,  useFactory: () => SplashScreenMock.instance() },
          { provide: Platform, useFactory: () => PlatformMock.instance() },
          { provide: Settings, useClass: SettingsServiceStub }    ]   });  })  );
  beforeEach(() => {
    fixture = TestBed.createComponent(MyApp);
    component = fixture.componentInstance;  });
  it("should be created", () => {
    expect(component instanceof MyApp).toBe(true);  });
  it("should have 14 pages", () => {
    expect(component.pages.length).toBe(14);  });
  it("root should be tutorial", () => {
//console.log(component);
  expect(component.rootPage).toBe('TutorialPage');  }); });</pre>


### For video check this link below : 
[Click Link](https://youtu.be/aef6q140QEw)
<br>
### Source Code:
[Click Link](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_4/MyApp)
<br>
### All Codes & Files in this link below : 
[Click Link](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_4)


### Conclusion:
In conclusion, we were able to do Lab 4 after we failed many times. However, with some help we did it finally .Also, we  learn how to use API and with ionic in WebStorm app.
