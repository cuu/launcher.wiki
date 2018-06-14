
## Extension Entry: ##  
```
class APIOBJ(object):

    _Page = None
    def __init__(self):
        pass
    def Init(self,main_screen):
        self._Page = HelloWorldPage()      ## <-  Entry Page Class
        self._Page._Screen = main_screen
        self._Page._Name ="HelloWorld"
        self._Page.Init()
        
    def API(self,main_screen):
        if main_screen !=None:
            main_screen.PushPage(self._Page)
            main_screen.Draw()
            main_screen.SwapAndShow()

OBJ = APIOBJ()
def Init(main_screen):    
    OBJ.Init(main_screen)
def API(main_screen):
    OBJ.API(main_screen)
```

Every extension needs an **APIOBJ** class to be the enter point  
to **Init** and **Call** later  
 
**Init** and **API** both have the main_screen as the only Argument , which is the main screen class for all GUI parts accessing

In APIOBJ's Init() ,mainly just initialize the Entry Page Class, eg: above is HelloWorldPage()

In APIOBJ's API(), We just Push the Page inited in Init() to be the front page of the PageStack, then leave all power to it 


### Next: Page ###

The most core UI element is **Page** ,
every extension is a child class of Page  

Page has two CallBacks:  

**OnLoadCb**:  
Invoked when Page is push to be the front ,normally we do some resets here

**OnReturnBackCb**:  
Invoked when Page is pushed back from other page , like ReturnToUpLevelPage()

The core event handler is  **KeyDown(self,event)**, Since GameShell has no mouse ,just keydown events need to cared   

In **KeyDown**, We Put All **GamePad** keys definations in  
> _sys.py/UI/keys_def.py_   

let the **config.py** to chose which keymap we'll use, There is just two keymaps, **GameShell** or **PC**   
Then to compare **event.key** to **CurKeys** to run functions  


Every UI element showed up through **Draw()**

In **Draw()** there is two Surface for drawing, mostly I use **CanvasHWND** to draw which is inherited from the **MainScreen**'s **CanvasHWND** 
But When the UI element needs self custom Surface, we need to shift **CanvasHWND** to **HWND**,and create custom surface on **CanvasHWND**,then Use Blit to draw to **HWND**  
So under normal circumstances ,**HWND** is always a nil 


Every folder containing **__init__.py** will be considered as an extension, and the program will automatically look for two functions, **Init** and **API**.