### Main Game Page
<br>

![image](https://github.com/quothraven1122/HangMan/assets/102286920/a2e5321b-8c73-4cd7-a451-50f6411d956f)
* 버튼 누르면 word에 포함된 character인지 확인해주기
* 버튼을 눌렀는데 해당 알파벳이 포함된 character이라면 
    * 띠딩 효과음 틀기
    * 해당 알파벳 버튼을 없애기 -> 문제 조건
    * (근데 사실 개인적으로 마음에 안드는 기능이다. 자꾸 알파벳 버튼 위치가 달라져서 성가실것 같다.)
```js
document.querySelectorAll(".alphabet").forEach(item =>{
        item.addEventListener('click', (e)=>{
            //이게 내가 원래 생각한 기능이다. 이미 누른 녀석은 회색으로 색깔이 변하고 다시 클릭 못하게 만드는 코드다.
            e.target.closest('div').style.backgroundColor = "gray";
            e.target.closest('div').style.pointerEvents = "none";
            
            //확인해봤는데 클릭한 알파벳이 단어에 포함되지 않았을때 안에 내용을 빨갛게 바꾸기
            let check = checkAnswer(e.target.innerText);
            if (!check) e.target.closest('div').style.color = 'red';

            //이게 조건 6번이긴 한데 근데 솔직히 이런 기능이 없는 게 나은 것 같다. 누른 알파벳 중 틀린 놈들을 아예 없애는 코드다.
            else e.target.closest('div').remove();
        })
    })
```
* indexOf로 해당 알파벳을 밑줄에 채워준다.
    * 모든 밑줄(span)을 querySelectorAll(".underline")로 찾아준다.
    * 몇번째 '밑줄'을 바꿔야하는지를 wordUnerlines[index]로 찾아준다.
    * .innerText로 밑줄 안에 해당 알파벳을 넣어준다.
    * 해당 알파벳이 더 있는지 확인하고, 더 있으면 indexOf로 다음 위치는 어디있는지 확인해주고 반복한다.

* 버튼을 눌렀는데 해당 알파벳이 포함되지 않은 character이라면 
    * 퍼벅 효과음 틀어주기
    * 틀린 개수 증가, 남은 찬스 개수 감소
    * 해당 알파벳 빨간색으로 바꾸기

* 틀린 개수에 따라 얼굴 모양이 다르게 만들기    
![image](https://github.com/quothraven1122/HangMan/assets/102286920/4b98e018-b218-4c01-b00d-522c65751231)
```js
switch(num){
                case 1:
                    $("#hanger").style.display = "block";
                    return;
                case 2:
                    $("#rope").style.display = "block";
                    return;
                case 3:
                    $("#face").style.display = "block";
                    return;
                case 4:
                    $("#body").style.display = "block";
                    $("#face").src = './src/img/intermediateFace.png'
                    $("#face").style.height = "6vw";
                    $("#face").style.top = "6vh";
                    return;
                case 5:
                    $("#larm").style.display = "block";
                    return;
                case 6: 
                    $("#rarm").style.display = "block";
                    return;
                case 7:
                    $("#lleg").style.display = "block";
                    $("#face").src = './src/img/EndFace.png'
                    $("#face").style.height = "6vw";
                    $("#face").style.top = "6vh";
                    return;
                case 8:
                    //8번 틀리면 나타나는 함수
                    $("#rleg").style.display = "block";
                    setTimeout(() => {
                        $("#music").src = "";
                        loseSound.play();
                        $("#endScreen").style.display = "flex";
                        $("#endComment").innerText = "LOSE";
                        $("#endExplanation").innerText = `The Answer was ${word}`;
                        $("#tryAgainBtn").addEventListener("click",()=>{
                            location.reload();
                        })

                      }, 1000);
                    return;
            }
```
p.s. 대회 운영진에게 제출한 배포 링크는.... src를 잘못 넣어서 이미지가 제대로 안 뜨고 있는 상태이다.   
꼭 기억하자,   
src로 **상대 경로를 넣을때는 javascript 파일 기준으로 하는 것이 아니라 js를 받는 HTML 기준으로** 경로 잡아줘야 한다.

* posiiton absolute로 그림의 모든 부위들의 위치를 미리 정해주기
> ★문제점, 화면 크기에 따라 top, left에 부과해야하는 "비율"이 달라야하는데 그럴 시간이 없어서 다른 사람 컴퓨터로 보면 약간 다르게 생김

![image](https://github.com/quothraven1122/HangMan/assets/102286920/497aa3b4-2d75-47b2-8362-9e13ccf9f31c)

* 시작할때는 display none으로 해서 안보이게 하기
* 점점 틀릴수록 display block으로 변환시켜 나타나게 하기 
* 팔과 다리, 얼굴이 움직이게 애니메이션 추가
```css
#rarm{
    left:15vw;
    top:7vw;
    animation:rarmMove 2s infinite alternate;
    transform-origin: 25% 25%;
}
@keyframes rarmMove {
    from {transform: rotate(-50deg);}
    to {transform: rotate(10deg);}
  }
```
