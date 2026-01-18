// Returns a random DNA base
const returnRandBase = () => {
  const dnaBases = ['A', 'T', 'C', 'G']
  return dnaBases[Math.floor(Math.random() * 4)] 
}

// Returns a random single strand of DNA containing 15 bases
const mockUpStrand = () => {
  const newStrand = []
  for (let i = 0; i < 15; i++) {
    newStrand.push(returnRandBase())
  }
  return newStrand
}

const pAequorFactory = (number, array) => {
  return {
    specimenNum: number,
    dna: array,
    // Simulate P. aequor‘s high rate of mutation (change in its DNA)
    mutate() {
    let randomIndex = Math.floor(Math.random() * this.dna.length);
    let currentBase = this.dna[randomIndex];
    let newBase = returnRandBase();
    while (newBase === currentBase) {
      newBase = returnRandBase();
    }
    this.dna[randomIndex] = newBase;
    return this.dna;
    },
    // Compare the DNA sequences of different P. aequor -- compare the current pAequor‘s .dna with the passed in pAequor‘s .dna and compute how many bases are identical and in the same locations.
    compareDNA(otherPAequor) {
      let count = 0;
      for (let i = 0; i < this.dna.length; i++) {
        if (this.dna[i] === otherPAequor.dna[i]) {
          count++;
        }
      }
      let percent = (count / this.dna.length) * 100;
      console.log(`specimen #${this.specimenNum} and specimen #${otherPAequor.specimenNum} have ${percent.toFixed(2)}% DNA in common`);
    },
    // P. aequor have a likelier chance of survival if their DNA is made up of at least 60% 'C' or 'G' bases
    willLikelySurvive(){
      let count = 0;
      for (let i = 0; i < this.dna.length; i++) {
      if (this.dna[i] === 'C' || this.dna[i] === 'G') {
        count++;
      }
      }
      let percentSurvive = (count/this.dna.length)*100;
      if (percentSurvive >= 60){
        return true
      } else {
        return false
      }
    },
    // returns the complementary DNA strand -- 'A's match with 'T's and vice versa. Also, 'C's match with 'G's and vice versa
    complementStrand() {
      let complement = [];
      for (let i = 0; i < this.dna.length; i++) {
        if (this.dna[i] === 'A') {
          complement.push('T');
        } else if (this.dna[i] === 'T') {
          complement.push('A');
        } else if (this.dna[i] === 'C') {
          complement.push('G');
        } else if (this.dna[i] === 'G') {
          complement.push('C');
        }
      }
      return complement;
    },
  }
}

// 30 instances of pAequor that can survive in their natural environment stored in an array

let survivingPAequors = [];
let specimenNum = 1;

while (survivingPAequors.length < 30) {
  let newOrganism = pAequorFactory(specimenNum, mockUpStrand());
  if (newOrganism.willLikelySurvive()) {
    survivingPAequors.push(newOrganism);
  }
  specimenNum++;
}

let maxPercent = 0;
let mostRelated = [];

for (let i = 0; i < survivingPAequors.length; i++) {
  for (let j = i + 1; j < survivingPAequors.length; j++) {
    let count = 0;
    for (let k = 0; k < survivingPAequors[i].dna.length; k++) {
      if (survivingPAequors[i].dna[k] === survivingPAequors[j].dna[k]) {
        count++;
      }
    }
    let percent = (count / survivingPAequors[i].dna.length) * 100;
    if (percent > maxPercent) {
      maxPercent = percent;
      mostRelated = [survivingPAequors[i], survivingPAequors[j]];
    }
  }
}

// see the result
console.log(
  `The most related are specimen #${mostRelated[0].specimenNum} and specimen #${mostRelated[1].specimenNum} with ${maxPercent.toFixed(2)}% DNA in common.`
);







