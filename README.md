import numpy as np
import matplotlib.pyplot as plt 

#Création d'une matrice NxN avec des nombres aléatoires entre 0 et 1 
#puis transformation de la matrice en matrice de booléens grace à p. 

def generation_grille(N,p):
    grille = np.random.random((N,N,N)) < p
    return grille 

#test de la fonction generation de la grille avec N = 5, p = 0.6 
grille_test = generation_grille(5,0.6)
print(grille_test)

#verification de la proportion des sites occupés
print(np.mean(generation_grille(100,0.6)))

#Creation d'une fonction pour afficher la grille avec matplotlib
def afficher_grille(grille):
  
    plt.imshow(grille[:,:,0], cmap = "gray_r")
    plt.axis("off")
    plt.show()


def voisins(i, j, p, N, forme='cube'):
   
    voisin_valides = []    
    candidats = [[i, j, p+1], [i, j, p-1], 
                 [i-1, j, p], [i+1, j, p],  
                 [i, j-1, p], [i, j+1, p],
                [i,j+1,p+1],[i,j-1,p+1],
                [i+1,j,p+1],[i-1,j,p+1],
                [i+1,j+1,p+1],[i-1,j+1,p+1],
                 [i+1,j-1,p+1],[i-1,j-1,p+1],
                                  [i,j+1,p-1],[i,j-1,p-1],
                [i+1,j,p-1],[i-1,j,p-1],
                [i+1,j+1,p-1],[i-1,j+1,p-1],
                 [i+1,j-1,p-1],[i-1,j-1,p-1],
                                  [i-1, j+1, p], [i+1, j+1, p],
                                  [i-1, j-1, p], [i+1, j-1, p]]
                
    
    for a, b, c in candidats:
        if 0 <= a < N and 0 <= b < N and 0 <= c < N:
            voisin_valides.append([a, b, c])
    
    return voisin_valides


# Test de la fonction voisins
print("=== Test de la fonction voisins (3D) ===")
print("Voisins de (0,0,0) dans cube 5x5x5:", voisins(0, 0, 0, 5))
print("Voisins de (2,2,2) dans cube 5x5x5:", voisins(2, 2, 2, 5))


def exploration_amas(grille, depart, visites):
  
    N = grille.shape[0]
    pile = [depart]
    amas = []
    visites.add(depart)
    
    while pile:
        i, j, p = pile.pop()
        amas.append((i, j, p))
        
        for a, b, c in voisins(i, j, p, N):
            if grille[a, b, c] and (a, b, c) not in visites:
                visites.add((a, b, c))
                pile.append((a, b, c))
    
    return amas


def trouver_amas(grille):
  
    N = grille.shape[0]
    visites = set()
    liste_amas = []
    
    for i in range(N):
        for j in range(N):
            for p in range(N):  
                if grille[i, j, p] and (i, j, p) not in visites:
                    amas = exploration_amas(grille, (i, j, p), visites)
                    liste_amas.append(amas)
    
    return liste_amas


def amas_percole_verticalement(amas, N):
  
    touche_haut = False
    touche_bas = False
 
    for i, j, p in amas:
        if p == 0:
            touche_haut = True
        if p == N-1:
            touche_bas = True
    
    return touche_haut and touche_bas


def amas_percole_horizontalement(amas, N):
  
    touche_gauche = False
    touche_droite = False
    
    for i, j, p in amas:
        if i == 0:
            touche_gauche = True
        if i == N-1:
            touche_droite = True
    
    return touche_gauche and touche_droite


def amas_percole_devantement(amas, N):
  
    touche_devant = False
    touche_derriere = False
    
    for i, j, p in amas:
        if j == 0:
            touche_devant = True
        if j == N-1:
            touche_derriere = True
    
    return touche_devant and touche_derriere
    
def percole(grille):
  
    N = grille.shape[0]
    liste_amas = trouver_amas(grille)
    
    for amas in liste_amas:
        if amas_percole_verticalement(amas, N) or amas_percole_horizontalement(amas, N) or amas_percole_devantement(amas, N): 
            return True
    
    return False


print("\n=== Test de percolation 3D ===")

grille_vert_3d = np.zeros((5,5,5), dtype=bool)
for p in range(5):
    grille_vert_3d[2, 2, p] = True 
print("Percolation verticale 3D:", percole(grille_vert_3d))

grille_non = np.zeros((5,5,5), dtype=bool)
print("Grille vide 3D:", percole(grille_non))


print("\n=== Test pour différentes valeurs de p (3D) ===")


pc_cube = 0.105

for p in [0.005, 0.105, 0.130, 0.5]:
    grille = generation_grille(20, p) 
    print("p=", p, "Est ce qu'elle percole ?", percole(grille))
    if p in [0.005, 0.105, 0.130, 0.5]:
        afficher_grille(grille)


def proba_percolation(N, p, nb_repetitions):
    compteur_percolation = 0
    
    for k in range(nb_repetitions):
        grille = generation_grille(N, p)
        if percole(grille):
            compteur_percolation += 1
    
    proba = compteur_percolation / nb_repetitions
    return proba


# Test de la fonction proba_percolation
print("\n=== Test de proba_percolation 3D ===")
N = 30  
repets = 100 

print("p=0.005 :", proba_percolation(N, 0.005, repets))
print("p=0.1 :", proba_percolation(N, 0.1, repets))
print("p=0.5 :", proba_percolation(N, 0.5, repets))


print("\n=== Calcul pour plusieurs valeurs de p (3D) ===")
N = 30
repets = 50
valeurs_p = np.linspace(0, 0.3, 20) 

probabilites = []

for p in valeurs_p:
    proba = proba_percolation(N, p, repets)
    probabilites.append(proba)
    print("p=", round(p, 4), "probabilité de percolation=", proba)


plt.plot(valeurs_p, probabilites)

plt.axvline(0.105, linestyle="--", label="seuil critique théorique (thetahedron 3D, p_c≈0.105)")

plt.xlabel("Probabilité d'occupation p")
plt.ylabel("Probabilité de percolation")
plt.title(f"Probabilité de percolation (réseau thetahedral 3D) pour {N} x {N} x {N}, {repets} répétitions")
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()

print("\n=== Fin de la simulation ===")
print("Pour le réseau thetahedral 3D, le seuil critique théorique est p_c ≈ 0.105")
print("C'est la valeur pour la percolation de sites sur un réseau thetaheral simple.")
