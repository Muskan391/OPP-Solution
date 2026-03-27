#include <iostream>
using namespace std;

// ================= BASE CLASS =================
class Hero {
protected:
    string heroName;
    string heroType;
    int healthPoints;
    double powerLevel;
    double experiencePoints;

public:
    Hero(string name, string type, int hp, double power, double exp) {
        heroName = name;
        heroType = type;
        healthPoints = hp;
        powerLevel = power;
        experiencePoints = exp;
    }

    // Common function (same for all)
    void showGameMessage() {
        cout << "\n========== FANTASY BATTLE ARENA ==========\n";
        cout << "Each hero fights with unique abilities.\n";
        cout << "Attack and Defense depend on hero type.\n";
        cout << "==========================================\n";
    }

    // Pure virtual functions (must override)
    virtual double attack() = 0;
    virtual double defend() = 0;

    // Display common info
    void displayBasicInfo() {
        cout << "\nHero Name: " << heroName;
        cout << "\nHero Type: " << heroType;
        cout << "\nHealth Points: " << healthPoints;
        cout << "\nPower Level: " << powerLevel;
        cout << "\nExperience Points: " << experiencePoints;
    }
};

// ================= WARRIOR CLASS =================
class Warrior : public Hero {
private:
    string weaponName;
    double armorStrength;
    double rageLevel;

public:
    Warrior(string name, int hp, double power, double exp,
            string weapon, double armor, double rage)
        : Hero(name, "Warrior", hp, power, exp) {
        weaponName = weapon;
        armorStrength = armor;
        rageLevel = rage;
    }

    void displayInfo() {
        displayBasicInfo();
        cout << "\nWeapon: " << weaponName;
        cout << "\nArmor Strength: " << armorStrength;
        cout << "\nRage Level: " << rageLevel << endl;
    }

    double attack() {
        return powerLevel + (rageLevel * 2) + (experiencePoints * 0.5);
    }

    double defend() {
        return armorStrength + (healthPoints * 0.3);
    }
};

// ================= MAGE CLASS =================
class Mage : public Hero {
private:
    string spellName;
    double manaPoints;
    double magicMultiplier;

public:
    Mage(string name, int hp, double power, double exp,
         string spell, double mana, double multiplier)
        : Hero(name, "Mage", hp, power, exp) {
        spellName = spell;
        manaPoints = mana;
        magicMultiplier = multiplier;
    }

    void displayInfo() {
        displayBasicInfo();
        cout << "\nSpell: " << spellName;
        cout << "\nMana Points: " << manaPoints;
        cout << "\nMagic Multiplier: " << magicMultiplier << endl;
    }

    double attack() {
        return powerLevel * magicMultiplier + (manaPoints * 0.7);
    }

    double defend() {
        return (manaPoints * 0.5) + (experiencePoints * 0.4);
    }
};

// ================= ARCHER CLASS =================
class Archer : public Hero {
private:
    string bowType;
    int arrows;
    double accuracyRate;

public:
    Archer(string name, int hp, double power, double exp,
           string bow, int arr, double accuracy)
        : Hero(name, "Archer", hp, power, exp) {
        bowType = bow;
        arrows = arr;
        accuracyRate = accuracy;
    }

    void displayInfo() {
        displayBasicInfo();
        cout << "\nBow Type: " << bowType;
        cout << "\nArrows: " << arrows;
        cout << "\nAccuracy Rate: " << accuracyRate << endl;
    }

    double attack() {
        return (powerLevel * accuracyRate) + (arrows * 0.2);
    }

    double defend() {
        return (accuracyRate * 10) + (experiencePoints * 0.3);
    }
};

// ================= MAIN FUNCTION =================
int main() {

    // Create objects
    Warrior w("Thor", 150, 80, 50, "Axe", 70, 40);
    Mage m("Merlin", 100, 60, 80, "Fireball", 120, 1.5);
    Archer a("Robin", 120, 65, 60, "Longbow", 50, 0.9);

    // Show common message
    w.showGameMessage();

    // Display profiles + battle results
    cout << "\n===== WARRIOR =====";
    w.displayInfo();
    double wAttack = w.attack();
    double wDefense = w.defend();
    cout << "Attack Value: " << wAttack;
    cout << "\nDefense Value: " << wDefense << endl;

    cout << "\n===== MAGE =====";
    m.displayInfo();
    double mAttack = m.attack();
    double mDefense = m.defend();
    cout << "Attack Value: " << mAttack;
    cout << "\nDefense Value: " << mDefense << endl;

    cout << "\n===== ARCHER =====";
    a.displayInfo();
    double aAttack = a.attack();
    double aDefense = a.defend();
    cout << "Attack Value: " << aAttack;
    cout << "\nDefense Value: " << aDefense << endl;

    // ================= SUMMARY =================
    cout << "\n========== BATTLE SUMMARY ==========\n";

    double maxAttack = wAttack;
    string bestHero = "Warrior";

    if (mAttack > maxAttack) {
        maxAttack = mAttack;
        bestHero = "Mage";
    }

    if (aAttack > maxAttack) {
        maxAttack = aAttack;
        bestHero = "Archer";
    }

    cout << "Highest Attack Hero: " << bestHero;
    cout << "\nAttack Value: " << maxAttack;
    cout << "\n===================================\n";

    return 0;
}
