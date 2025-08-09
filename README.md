# Fixiee
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Fixie Gear Race</title>
<style>
  body {
    margin: 0;
    background: #222;
    overflow: hidden;
  }
  canvas {
    display: block;
    margin: auto;
    background: #444;
    border: 3px solid #fff;
  }
</style>
</head>
<body>
<canvas id="gameCanvas" width="400" height="600"></canvas>
<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let player = { x: 180, y: 500, w: 40, h: 60, color: "cyan", speed: 5 };
let rivals = [];
let roadLines = [];
let score = 0;
let gameOver = false;

// Crear rival
function createRival() {
  let x = Math.random() * (canvas.width - 40);
  rivals.push({ x: x, y: -60, w: 40, h: 60, color: "orange", speed: 3 + Math.random() * 2 });
}

// Crear línea de calle
function createRoadLine() {
  roadLines.push({ x: canvas.width /
