1-1. 맨 처음 화면   

<br>
  
![image](https://github.com/quothraven1122/HangMan/assets/102286920/5575cd34-ecae-4b5c-9847-d799659d1908)

* 게임 브금 넣기

* 애니메이션이 부여된 "HANGMAN" 페이지 타이틀 만들기     
> ★ HANGMAN을 하나의 태그에 넣은 것이 아니라, 여러개로 나눠서 했다.     
> -> CSS 애니메이션을 부과하기 위해서 했다. 

```html
<div id="startPage">
        <!--클릭하면 위에 audio 태그의 음악이 틀어지는 이미지-->
        <img src="./src/img/play-button.png" id="playMusic">
        <h1 id="gameTitle">
            <span style="--i:1">H</span>
            <span style="--i:2">A</span>
            <span style="--i:3">N</span>
            <span style="--i:4">G</span>
            <span style="--i:5">M</span>
            <span style="--i:6">A</span>
            <span style="--i:7">N</span>
        </h1>
        <button id="startButton">Start!</button>
        <p id="choices">
            <span id="choice1"></span>
            <span id="choice2"></span>
            <span id="choice3"></span>
        </p>
</div>
```
```css
#gameTitle{
    font-size: 100px;
    font-family: 'Bangers', cursive;
    animation: 2s rightToLeft ease-out 1;   
}
#gameTitle span{
    position:relative;
    display: inline-block;
    animation: 1s waivy infinite;
    animation-delay: calc(.1s * var(--i));
}

@keyframes rightToLeft {
  0% {
    opacity: 0;
    transform: translateX(80%);
  }
  20% {
    opacity: 0;
  }
  50% {
    opacity: 1;
    transform: translateX(0%);
  }
  100% {
    opacity: 1;
    transform: translateX(0%);
  }
}
@keyframes waivy {
    10%,40%,100% {
      transform: translateY(0)
    }
    20% {
      transform: translateY(-20px)
    }
  }
```

* 버튼 색깔을 화려하게 했다.
```css
#startButton{
    background-image: linear-gradient(
         -225deg,
        #231557 0%,
        #44107a 29%,
        #ff1361 67%,
        #fff800 100%
    );
    color:white;
	...
}
```

<br><br>

1-2 시작 버튼 누른 후 화면   
<br>

![image](https://github.com/quothraven1122/HangMan/assets/102286920/089fcc9d-28c9-44e3-866f-ea67875178f6)   
* Start 버튼에 클릭을 위한 addEventListener을 달았다.
* json 파일에 저장된 단어들을 꺼내냈다. 
```js
import data from '../json/words.json' assert { type: 'json' };
```
* Math.random으로 중 3가지 옵션을 뽑는다
* innerText로 내용이 빈 span들에 단어 옵션 이름들을 넣어준다.
* 부모인 #choices에 click addEventListener을 달아서 **사용자가 어떤 단어를 골랐는지**(span) 확인해준다.    
-> word라는 변수에 저장
```js
$("#startButton").addEventListener("click",()=>{
    //...생략
    $("#choices").addEventListener("click",(e)=>{
        word = e.target.innerText;
        //...생략
        }
        //..생략
    })
    })
```
* 단어를 고르자마자 단어 길이만큼 밑줄(span의 **border-bottom**으로 표현)을 그어주고 startpage를 없애고 본 게임 화면으로 전환한다. 
```js
for (let i =0; i<word.length; i++){
    $("#underlines").insertAdjacentHTML("beforeend",
    `<span class="underline"></span>`)
}
$("#startPage").style.display = "none";
hangmanGame();
```

