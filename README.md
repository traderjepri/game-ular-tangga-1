# game-ular-tangga-1
game ular tangga
let position = 1

const snakes = {
16:6,
48:30,
64:60,
79:19,
93:68,
95:24,
97:76,
98:78
}

const ladders = {
1:38,
4:14,
9:31,
21:42,
28:84,
36:44,
51:67,
71:91,
80:100
}

function createBoard(){
const board = document.getElementById("board")

for(let i=100;i>=1;i--){
let square = document.createElement("div")
square.classList.add("square")
square.id="square"+i
square.innerText=i
board.appendChild(square)
}

updatePlayer()
}

function updatePlayer(){
document.querySelectorAll(".player").forEach(p=>p.remove())

let player=document.createElement("div")
player.classList.add("player")
player.innerText="P"

document.getElementById("square"+position).appendChild(player)
}

function rollDice(){

let dice = Math.floor(Math.random()*6)+1
position += dice

if(snakes[position]){
position = snakes[position]
}

if(ladders[position]){
position = ladders[position]
}

if(position>100){
position=100
}

updatePlayer()

document.getElementById("info").innerText =
"Dadu: "+dice+" | Posisi Player: "+position

if(position===100){
alert("Kamu Menang!")
position=1
updatePlayer()
}

}

createBoard()
