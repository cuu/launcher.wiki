# 扩展入口类: #  
```python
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

每个扩展都有一个 **APIOBJ** 的类作为以后Init和Call的入口
 
**Init** and **API** 函数只有一个参数:  ↪️  main_screen , 它是一个 **MainScreen** 类，可以通过它使用所有GUI控件

在 APIOBJ's Init() 中主要是对 Entry Page Class，起始类的初始化, 如上代码中的 HelloWorldPage()

在 APIOBJ's API() 中主要是把在 Init() 函数中 初始化完成的Page 类 推入栈最顶层展现出来，此时界面所有控制权交于此类 


## 接下来，关于 Page 类 ##

最核心的UI 元素就是 **Page** 类
每个扩展都是这个 **Page** 类的继承者  
**Page** 代表了屏幕中央除去**TitleBar**和**FootBar**的区域

***
### 回调函数 ###  
**Page** 类有两个回调函数:  

**OnLoadCb**:  
在 Page 页面 被推入栈最顶层展现时激发此函数

**OnReturnBackCb**: 
在 Page 页面 被推回栈最顶层时激发此函数，如 ReturnToUpLevelPage()之后 

***
### 事件 ###  
核心的事件只有一个，**KeyDown(self,event)** ,GameShell只有键盘没有鼠标，所以 按键事件是唯一需要关注的

在**KeyDown** 事件中要用到的所有 **GamePad** 的按键定义都在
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

比对 **event.key** 和 **CurKeys**  运行代码功能

在 **config.py** 中可以选择使用哪一个键盘按键映射， 目前只有两个映射， **GameShell** 和 **PC**


***
### 绘制 ###
所有UI元素都是通过 **Draw()** 展现

在 **Draw()** 中，有两个 surface 用来绘制，通常情况只需要用到 **CanvasHWND** 并将**HWND** 设为nil,所有UI元素的**CanvasHWND**  一般是继承来自 **MainScreen**的 **CanvasHWND**

但如果 UI 元素需要 绘制私有 Surface , 则只需让 **CanvasHWND** 成为私有Surface, **HWND** 代替原来 **CanvasHWND**的功能
然后通过 HWND的Blit 将私用 Surface 绘制在 HWND上以最终展现出来


每个包含 **\_\_init\_\_.py** 文件夹 都将被视化是 一个UI的扩展包  
**Launcher** 会自动导入(\_\_import\_\_)这个扩展包，并寻找其中的 **Init**和 **API**函数用以 初始化和 运行

----


```python
# -*- coding: utf-8 -*- 

import pygame
#import math
import subprocess

#from beeprint import pp
from libs.roundrects import aa_round_rect
#import gobject
#from wicd import misc 
## local UI import
from UI.constants import Width,Height,ICON_TYPES
from UI.page   import Page,PageSelector
from UI.label  import Label
from UI.fonts  import fonts
from UI.util_funcs import midRect
from UI.keys_def   import CurKeys
from UI.scroller   import ListScroller
from UI.icon_pool  import MyIconPool
from UI.icon_item  import IconItem
from UI.multilabel import MultiLabel

class InfoPageListItem(object):
    _PosX = 0
    _PosY = 0
    _Width = 0
    _Height = 20

    _Labels = {}
    _Icons  = {}
    _Fonts  = {}

    _LinkObj = None
    
    def __init__(self):
        self._Labels = {}
        self._Icons  = {}
        self._Fonts  = {}

    def SetSmallText(self,text):
        
        l = MultiLabel()
        l.SetCanvasHWND(self._Parent._CanvasHWND)
        l.Init(text,self._Fonts["small"])
        
        self._Labels["Small"] = l

        #if self._Labels["Small"]._Width > self._Width:
        #    self._Width = self._Labels["Small"]._Width
        if self._Labels["Small"]._Height >= self._Height:
            self._Height = self._Labels["Small"]._Height+10
        
    def Init(self,text):

        #self._Fonts["normal"] = fonts["veramono12"]
        
        l = Label()
        l._PosX = 10
        l.SetCanvasHWND(self._Parent._CanvasHWND)

        l.Init(text,self._Fonts["normal"])
        self._Labels["Text"] = l
        
    def Draw(self):
        
        self._Labels["Text"]._PosY = self._PosY
        self._Labels["Text"].Draw()

        if "Small" in self._Labels:
            self._Labels["Small"]._PosX = self._Labels["Text"]._Width + 16 
            self._Labels["Small"]._PosY = self._PosY 
            self._Labels["Small"].Draw()
        
        
    

class HelloWorldPage(Page):
    _FootMsg =  ["Nav.","","","Back",""]
    _MyList = []
    _ListFontObj = fonts["varela13"]
    
    _AList = {}

    _Scrolled = 0
    
    _BGwidth = 320
    _BGheight = 240-24-20

    _DrawOnce = False
    _Scroller = None
    
    def __init__(self):
        Page.__init__(self)
        self._Icons = {}

    def HelloWorld(self):

        hello = {}
        hello["key"] = "helloworld"
        hello["label"] = "HelloWorld "
        hello["value"] = "GameShell"
        self._AList["hello"] = hello                    
            
    def GenList(self):
        
        self._MyList = []
        
        start_x  = 0
        start_y  = 10
        last_height = 0

        for i,u in enumerate( ["hello"] ):
            if u not in self._AList:
                continue
            
            v = self._AList[u]
            
            li = InfoPageListItem()
            li._Parent = self
            li._PosX   = start_x
            li._PosY   = start_y + last_height
            li._Width  = Width
            li._Fonts["normal"] = self._ListFontObj
            li._Fonts["small"] = fonts["varela12"]
            
            if self._AList[u]["label"] != "":
                li.Init(  self._AList[u]["label"] )
            else:
                li.Init( self._AList[u]["key"] )

            li._Flag = self._AList[u]["key"]

            li.SetSmallText( self._AList[u]["value"] )
            
            last_height += li._Height
            
            self._MyList.append(li)
            
    def Init(self):
        if self._Screen != None:
            if self._Screen._CanvasHWND != None and self._CanvasHWND == None:
                self._HWND = self._Screen._CanvasHWND
                self._CanvasHWND = pygame.Surface( (self._Screen._Width,self._BGheight) )

        self._PosX = self._Index*self._Screen._Width 
        self._Width = self._Screen._Width ## equal to screen width
        self._Height = self._Screen._Height

        """
        bgpng = IconItem()
        bgpng._ImgSurf = MyIconPool._Icons["about_bg"]
        bgpng._MyType = ICON_TYPES["STAT"]
        bgpng._Parent = self
        bgpng.Adjust(0,0,self._BGwidth,self._BGheight,0)
        self._Icons["bg"] = bgpng
        """
        
        self.HelloWorld()
        
        self.GenList()

        self._Scroller = ListScroller()
        self._Scroller._Parent = self
        self._Scroller._PosX = self._Width - 10
        self._Scroller._PosY = 2
        self._Scroller.Init()
        self._Scroller.SetCanvasHWND(self._HWND)
        
    def ScrollDown(self):
        dis = 10
        if abs(self._Scrolled) <  int( (self._BGheight - self._Height)/2 + 0):
            self._PosY -= dis
            self._Scrolled -= dis
        
    def ScrollUp(self):
        dis = 10
        if self._PosY < 0:
            self._PosY += dis
            self._Scrolled += dis

        
    def OnLoadCb(self):
        self._Scrolled = 0
        self._PosY = 0
        self._DrawOnce = False

    def OnReturnBackCb(self):
        self.ReturnToUpLevelPage()
        self._Screen.Draw()
        self._Screen.SwapAndShow()
        
    def KeyDown(self,event):
        if event.key == CurKeys["A"] or event.key == CurKeys["Menu"]:
            self.ReturnToUpLevelPage()
            self._Screen.Draw()
            self._Screen.SwapAndShow()
        
        if event.key == CurKeys["Up"]:
            self.ScrollUp()
            self._Screen.Draw()
            self._Screen.SwapAndShow()
        if event.key == CurKeys["Down"]:
            self.ScrollDown()
            self._Screen.Draw()
            self._Screen.SwapAndShow()
        
                                
    def Draw(self):

        if self._DrawOnce == False:
            self.ClearCanvas()
            #self._Ps.Draw()
            if "bg" in self._Icons:
                self._Icons["bg"].NewCoord(self._Width/2,self._Height/2 + (self._BGheight - Height)/2 + self._Screen._TitleBar._Height)
                self._Icons["bg"].Draw()

            for i in self._MyList:
                i.Draw()
                
            self._DrawOnce = True
            
        if self._HWND != None:
            self._HWND.fill((255,255,255))
            
            self._HWND.blit(self._CanvasHWND,(self._PosX,self._PosY,self._Width, self._Height ) )
            
            self._Scroller.UpdateSize(self._BGheight,abs(self._Scrolled)*3)
            self._Scroller.Draw()
        
        


class APIOBJ(object):

    _Page = None
    def __init__(self):
        pass
    def Init(self,main_screen):
        self._Page = HelloWorldPage()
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


上述的 HelloWorld 文件夹 如果移入 ~/apps/Menu/ 下则变成顶层菜单项，即使没有图标 Launcher 也会 自动 生成 以首2个字母为内容的图标  
