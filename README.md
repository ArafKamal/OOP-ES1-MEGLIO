a)
[1] C(flip) P T CV
[2] flip: tastiera, 10 ore, Linux
[3] tastiera tastiera tastiera
[4] Linux Android Linux
[5] 10 6 3
[6] C(Mini-T) T Mini-T: Nessuno, 6 ore, Linux
[7] ~T ~C
[8] ~CV ~T ~P ~C

b1) 14
b2) Nella riga 1 viene stampato il nome Flip dato che viene chiamato direttamente dalla classe che eredita Computer, Convertibile, passando solo il nome direttamente. Nella riga 6, viene stampato Mini-T, dato che tablet eredita dalla classe Computer, e all'attributo nome, nel costruttore di base, viene passato "Nome"-T, è per questo motivo che appare quel -T.

c1) Non compila, dato che si andrebbero a creare due oggetti Computer diversi e la classe Convertibile non saprebbe quale metodo utilizzare, le funzioni diventando ambigue.
c2) Non compila, dato che la classe Convertibile non saprebbe quale dei due metodi ereditare ed utilizzare in caso se venisse chiamato.
c3) Compila, cambia: [4] Linux Android Linux, diventa [4] Linux Android Android

d) Nella riga 5, solo la prima chimata esegue la versione di Convertibile dato che è una chiamata dinamica, le altre due sono chiamate statiche, dato che si utilizzano ::, che serve per specificare staticamente quale metodo utilizzare di che classe. Per questo motivo le altre due chiamate sono entrambi diverse.

e)
#include <iostream>
#include <string>

using namespace std;

class Giocattolo {
protected:
	string nome;
public:
	Giocattolo(const string& n) : nome(n) {}
	virtual ~Giocattolo() = default;
	
	string funzione() const override { return "funzione"; }
	void stampa() const { cout << nome << ": " << funzione() << endl; }
}

class Peluche : virtual public Giocattolo {
public:
	Peluche(const string& n) : Giocattolo(n) {}
	virtual ~Peluche() = default;

	string funzione() const override { return "si abbraccia"; }
}

class Carillon : virtual public Giocattolo {
public:
	Carillon(const string& n) : Giocattolo(n) {}
	virtual ~Carillon() = default;

	string funzione() const override { return "suona una melodia"; }
}

public PelucheCarillon : public Peluche, public Carillon {
public:
	PelucheCarillon(const string& n) : Giocattolo(n), Peluche(n), Carillon(n) {}
	virtual ~PelucheCarillon() = default;

	string funzione() const override { return Peluche::funzione() + " e " + Carillon::funzione(); }
}

int main(){
	Giocattolo* p = new Giocattolo("Orso");
	Giocattolo* c = new Giocattolo("Stella");
	Giocattolo* pc = new Giocattolo("Ninna");

	p->stampa();
	c->stampa();
	pc->stampa();

	delete(p);
	delete(C);
	delete(pc);
}



