
# Extension Entry: #  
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
to Init and Call later  
 
**Init** and **API** both have the main_screen as the ↪️ only Argument , which is the **MainScreen** class for accessing of all GUI parts 

In APIOBJ's Init() ,mainly just initialize the Entry Page Class, eg: above is HelloWorldPage()

In APIOBJ's API(), We just Push the Page inited in Init() to be the front page of the PageStack, then leave all power to it 


## Next: Page ##

The most core UI element is **Page** ,
every extension is a child class of **Page**  
**Page** represents the area of middle screen ,besides the **TitleBar** and **FootBar**

***
### CallBacks ###  
**Page** has two CallBacks:  

**OnLoadCb**:  
Invoked when Page is pushed to be the front ,normally we do some resets here

**OnReturnBackCb**:  
Invoked when Page was pushed back from other page , like ReturnToUpLevelPage()

***
### Event ###  
The core event handler is  **KeyDown(self,event)**, Since GameShell has no mouse but keypad, only key events need to be cared   

In **KeyDown**, We Put All **GamePad** keys definations in  
> _sys.py/UI/keys_def.py_   

```
GameShell["Up"]   = pygame.K_UP
GameShell["Down"] = pygame.K_DOWN
GameShell["Left"] = pygame.K_LEFT
GameShell["Right"]= pygame.K_RIGHT
GameShell["Menu"] = pygame.K_ESCAPE
GameShell["X"]    = pygame.K_u
GameShell["Y"]    = pygame.K_i
GameShell["A"]    = pygame.K_j
GameShell["B"]    = pygame.K_k
GameShell["Vol-"] = pygame.K_SPACE
GameShell["Vol+"] = pygame.K_RETURN
GameShell["Space"] = pygame.K_SPACE
GameShell["Enter"] = pygame.K_k
GameShell["Start"] = pygame.K_RETURN

PC["Up"]    = pygame.K_UP
PC["Down"]  = pygame.K_DOWN
PC["Left"]  = pygame.K_LEFT
PC["Right"] = pygame.K_RIGHT
PC["Menu"]  = pygame.K_ESCAPE
PC["X"]     = pygame.K_x
PC["Y"]     = pygame.K_y
PC["A"]     = pygame.K_a
PC["B"]     = pygame.K_b
PC["Vol-"]  = pygame.K_SPACE
PC["Vol+"]  = pygame.K_RETURN
PC["Enter"] = pygame.K_RETURN
PC["Space"] = pygame.K_SPACE
PC["Start"] = pygame.K_s
```


let the **config.py** to chose which keymap we'll use, There is just two keymaps, **GameShell** or **PC**   
Then to compare **event.key** to **CurKeys** to run functions  

***
### Draw ###
Every UI element showed up through **Draw()**

In **Draw()** there is two Surface for drawing, mostly I use **CanvasHWND** to draw which is inherited from the **MainScreen**'s **CanvasHWND**   

But When the UI element needs self custom Surface, we need to shift **CanvasHWND** to **HWND**,and create custom surface on **CanvasHWND**,then Use Blit to draw to **HWND**  
So under normal circumstances ,**HWND** is always a nil 


Every folder containing **__init__.py** will be considered as an extension, and the program will automatically look for two functions, **Init** and **API**.

----

[HelloWorld Example](https://github.com/cuu/launcher/tree/develop/Menu/GameShell/10_Settings/HelloWorld)