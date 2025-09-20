// Lista de heróis com nome e XP
let herois = [
  { nome: "Arthas", xp: 800 },
  { nome: "Sylvanas", xp: 1500 },
  { nome: "Illidan", xp: 3500 },
  { nome: "Jaina", xp: 6500 },
  { nome: "Thrall", xp: 9000 },
  { nome: "Kael", xp: 12000 }
];

// Função para determinar o nível do herói
function determinarNivel(xp) {
  if (xp < 1000) {
    return "Ferro";
  } else if (xp >= 1000 && xp < 2000) {
    return "Bronze";
  } else if (xp >= 2000 && xp < 5000) {
    return "Prata";
  } else if (xp >= 5000 && xp < 7000) {
    return "Ouro";
  } else if (xp >= 7000 && xp < 9000) {
    return "Platina";
  } else if (xp >= 9000 && xp < 10000) {
    return "Ascendente";
  } else if (xp >= 10000 && xp < 12000) {
    return "Imortal";
  } else {
    return "Radiante";
  }
}

// Laço de repetição para mostrar cada herói e seu nível
for (let i = 0; i < herois.length; i++) {
  let heroi = herois[i];
  let nivel = determinarNivel(heroi.xp);

  console.log("O herói " + heroi.nome + " está no nível: " + nivel);

  // Mostrar evolução de XP de 1000 em 1000 até o valor do herói
  console.log("Evolução de XP de " + heroi.nome + ":");
  for (let j = 0; j <= heroi.xp; j += 1000) {
    console.log(" → " + heroi.nome + " alcançou " + j + " XP");
  }
  console.log("-------------------------------------------------");
}
