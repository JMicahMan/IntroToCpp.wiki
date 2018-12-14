| Juan Manzanares |
| :---          	|
| s188041       	|
| Code Design and Data Structure  |

## I. Requirements

1. Description of Problem

	- **Name**: ProjectShootPoot

	- **Problem Statement**: create a graphical game project
	- **Problem Specifications**:  Creation of a game project using the C++ programming language and maintained within a Version Control repository, either from a brief provided by your teacher or via your own brief approved by your teacher

-         The game must include:

    -   Graphical components, using a third-party library

    -   A Graphical User Interface

    -   Use of pre-made image assets

    -  Respond to Input devices

2. Input Information
- WASD keys to move, spacebar to shoot, esc to exit

3. Output Information
- game graphics
   
4. User Interface Information
	-Your health is on the top left and the base health is on the top right




            	               	 
## III Implementation Documentation

**Bullet.h**
```c++
#pragma once
#include "Vector2D.h"


struct Bullet
{
	Vector2D* position;

	Bullet()
	{
		position = new Vector2D();
		this->position->setX(-75.0f);
		this->position->setY(-75.0f); 
	}

	~Bullet()
	{
		
	}

	//What it says on the tin
	void moveBullet();

	bool operator == (const Bullet &rhs) const
	{		
		if (&rhs == nullptr)
			return false;
		return this->position->yCheck() == rhs.position->yCheck()
			&& this->position->xCheck() == rhs.position->xCheck();
	}

	bool operator != (const Bullet &rhs) const
	{		
		if (&rhs == nullptr)
			return false;
		return this->position->yCheck() != rhs.position->yCheck()
			|| this->position->xCheck() != rhs.position->xCheck();
	}
};
```

**Bullet.cpp**
```c++
#include "Bullet.h"

void Bullet::moveBullet()
{

	{
		if (position->xCheck() <= 1280)
		{
			position->setX(position->xCheck()+10.0f);//Juan added
		}
	}
}
```

**Enemy.h**
```c++
#pragma once
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

class Enemy
{

public:
	Vector2D * enemyCoor=new Vector2D;

	void setCoor()
	{
		srand(time(NULL));
		enemyCoor->setX(1280.0f);//Juan added
		enemyCoor->setY(rand() % 225 + 75 + rand() % 225 + 75);//Juan added
	}

	Enemy()
	{
		srand(time(NULL));
		enemyCoor->setX(1280.0f);//Juan added
		enemyCoor->setY(rand() % 550 + 150);//Juan added;
	}

	~Enemy()
	{
		;
	}

	void movementSpd()
	{
		enemyCoor->setX(enemyCoor->xCheck() + 50);
	}
};
```
**LinkListIterator.h**
```c++
#pragma once
#include "Bullet.h"
#include "Node.h"

////THIS IS A PLACEHOLDER FOR POSSIBLE CHANGES TO THE LINKLIST CODE

template <class T>
class linkedListIterator
{
private:
	Node<T>*current;
public:
	linkedListIterator()
	{
		current = nullptr;
	}
	linkedListIterator(Node<T>*node)
	{
		current = node;
	}
	T operator*()
	{
		return current->mData;
	}
	linkedListIterator<T> operator ++()
	{
		current = current->mNext;
		return *this;
	}
	bool operator == (const linkedListIterator<T>& rhs) const
	{
		return this->current->mData == rhs.current->mData;
	}
	bool operator != (const linkedListIterator<T>& rhs) const
	{
		return this->current->mData != rhs.current->mData;
	}
};

```
**LinkedList.h**
```c++
#pragma once
#include "LinkListIterator.h"
#include "Node.h"

////THIS IS A PLACEHOLDER FOR POSSIBLE CHANGES TO THE LINKLIST CODE

template <class T>
class LinkedListType
{
protected:
	int count;

	Node<T>*first;

	Node<T>*last;

public:

	const LinkedListType<T>& operator = (const LinkedListType<T>& other)
	{
		return other;
	}

	void initializeList()
	{
		first = nullptr;
		last = nullptr;

		count = 0;
	}

	bool isEmptyList() const
	{
		return (first == nullptr) ? true : false;
	}
	// checks if the list has any items within it

	////////////////PROBABLY WON'T NEED THIS SHIT

	void print() const
	{
		Node<T>*currPlace = new Node<T>;
		currPlace = first;
		while (currPlace != nullptr)
		{
			std::cout << currPlace->mData << std::endl;
			currPlace = currPlace->mNext;
		}
	}

	int length() const
	{
		return count;
	}

	void destroyList()
	{
		if (this->first != nullptr)
		{
			while (this->first != nullptr)
			{
				Node<T>*holdUp = this->first;
				this->first = holdUp->mNext;
				delete holdUp;
				count = 0;
			}
		}
		else
		{
			return;
		}
	}
	// empties the entire list

	T front() const
	{
		return first->mData;
	}
	// pulls out first value

	T back() const
	{
		return last->mData;
	}
	// pulls out last value

	virtual bool search(const T &)const = 0;

	virtual void insertFirst(const T&) = 0;

	virtual void insertLast(const T&) = 0;

	virtual void deleteNode(const T&) = 0;

	linkedListIterator <T> begin()
	{
		return linkedListIterator <T>(first);
	}
	// pulls out the first item

	linkedListIterator <T> end()
	{
		return linkedListIterator <T>(nullptr);
	}
	// pulls out last item

	LinkedListType()
	{
		initializeList();
	}

	LinkedListType(const LinkedListType<T>& original)
	{
		this->copyList(original);
	}

	~LinkedListType()
	{
		destroyList();
	}

private:

	void copyList(const LinkedListType<T>& original)
	{
		this->destroyList();

		Node<T>* pHolder = original.first;

		while (pHolder != nullptr)
		{
			this->insertLast(pHolder->mData);
			pHolder = pHolder->mNext;
		}
	}
};
```
**Node.h**
```c++
#pragma once

#include "UnorderedLinkList.h"

template <class T>
struct Node
{
	T mData;
	Node<T>* mNext;
};
```
**TestGame.h**
```c++
#pragma once
#include "Application.h"
#include "Renderer2D.h"
#include "UnorderedLinkList.h"
#include "Bullet.h"
#include "LinkedList.h"
#include "Enemy.h"

class TestGame : public aie::Application
{
public:
	TestGame();
	virtual ~TestGame();
	// Inherited via Application
	virtual bool startup() override;
	virtual void shutdown() override;
	virtual void update(float deltaTime) override;
	virtual void draw() override;



	int SpeedModifier();

	aie::Renderer2D* renderer;

protected:
	
	aie::Font*			m_font;
	aie::Font*			m_subtlety;
	aie::Texture*		m_shipTexture;
	aie::Texture*		m_base;
	aie::Texture*		m_bulletTexture;// Juan added
	aie::Texture*		m_basicEnemy;
	aie::Texture*		m_portal;
	aie::Texture*		m_gameOver;

	float m_cameraX, m_cameraY;
	float m_shipX, m_shipY;
	float m_rot;
	int m_scoreboard;
	float m_timer;
	float m_bulletX; //Juan added
	float m_bulletY; //Juan added
	int baseHp;
	int shipHp;
	UnorderedLinkedList<Bullet> bulletClub;
	Enemy standard;
};    
```
**TestGame.cpp**
```c++
#include "TestGame.h"
#include "Texture.h"
#include "Font.h"
#include "Input.h"
#include "Node.h"
#include <imgui.h>
#include <iostream>
#include <ctime>

TestGame::TestGame()
{
}
TestGame::~TestGame()
{
}
bool TestGame::startup()
{
	renderer = new aie::Renderer2D();
	
	m_shipTexture = new aie::Texture("./textures/Galaga_Fighter.png");
	m_base = new aie::Texture("./textures/metriodoBlock.png");
	m_portal = new aie::Texture("./textures/Eldritch.png");
	m_bulletTexture = new aie::Texture("./textures/bullet.png");//Juan added
	m_basicEnemy = new aie::Texture("./textures/enemy.png");//Juan added
	m_font = new aie::Font("./font/consolas.ttf", 26);
	m_subtlety = new aie::Font("./font/consolas.ttf", 18);
	m_gameOver = new aie::Texture("./textures/GameOver.png");// Juamn added
	bulletClub = UnorderedLinkedList<Bullet>();
	// Coordinates of camera
	m_cameraX = 0;
	m_cameraY = 0;
	
	// Coordinates of the ship
	m_shipX = 600;
	m_shipY = 400;
	m_bulletX = 600; //Juan added
	m_bulletY = 400; //Juan added
	baseHp = 5;
	shipHp = 3;

	// Coordinates of enemies
	//badiSpawnX = 1200;
	//badiSpawnY = 400;

	Enemy();

	standard.setCoor();

	m_scoreboard = 0;
	m_timer = 0;

	return true;
}

int TestGame::SpeedModifier()
{
	return (m_scoreboard < 1000) ? 1 : m_scoreboard / 1000;
}

void TestGame::shutdown()
{
	delete m_font;
	delete m_shipTexture;
	delete m_base;
	delete m_bulletTexture;//Juan added
	delete m_basicEnemy; //Juan added
	delete m_gameOver;//Juan added
	delete renderer;
}

void TestGame::update(float deltaTime)
{

	m_timer += deltaTime;


	
	aie::Input* input = aie::Input::getInstance();

	
	// WASD will move the ship, I guess (for the time being)
	if (m_shipY <= 695)
	{
		if (input->isKeyDown(aie::INPUT_KEY_W))
		{
			m_shipY += 250.0f *deltaTime;
			//m_bulletY += 250.0f *deltaTime;//Juan added
		}
	}

	if (m_shipX >= 220)
	{
		if (input->isKeyDown(aie::INPUT_KEY_A))
		{
			m_shipX -= 250.0f *deltaTime;
			//m_bulletX -= 250.0f *deltaTime;//Juan added
		}
	}

	if (m_shipY >=25)
	{
		if (input->isKeyDown(aie::INPUT_KEY_S))
		{
			m_shipY -= 250.0f *deltaTime;
			//m_bulletY -= 250.0f *deltaTime;//Juan added
		}
	}

	if (m_shipX <= 1115)
	{
		if (input->isKeyDown(aie::INPUT_KEY_D))
		{
			m_shipX += 250.0f *deltaTime;
			//m_bulletX += 250.0f *deltaTime;//Juan added
		}

	}
	


	////////////

	//This will be for the firng of the projectile
	
	if (bulletClub.length()<1)
	{
		if (input->wasKeyPressed(aie::INPUT_KEY_SPACE))//Juan added
		{
			Bullet* newBullet = new Bullet;

			newBullet->position->setX(m_shipX);
			newBullet->position->setY(m_shipY);
			bulletClub.insertFirst(*newBullet);


		}
	}

	//This is the process of the bullets

	if (bulletClub.length() > 0)
	{
		linkedListIterator<Bullet> current = bulletClub.begin();

		//goes through each active bullet
		for (int i = 0; i <= bulletClub.length(); i++)
		{
			Bullet a = *current;
			if (a.position->xCheck() > 1280)
			{
				Bullet& pHolder = *current;
				++current;
				bulletClub.deleteNode(pHolder);
				
				continue;
			}			

			//Ghetto hitbox for enemy and bullet

			if (a.position->xCheck() >= standard.enemyCoor->xCheck()-45&& 
				a.position->xCheck() <= standard.enemyCoor->xCheck() + 45 &&
				a.position->yCheck()>=standard.enemyCoor->yCheck() -45&& 
				a.position->yCheck()<=standard.enemyCoor->yCheck() + 45)
			{
				Bullet& pHolder = *current;
				++current;
				bulletClub.deleteNode(pHolder);
				
				standard.setCoor();
				m_scoreboard += 100;


				continue;
			}



			a.moveBullet();
		}
	}	

	//If the Enemy goes too far, Base takes damage

	if (standard.enemyCoor->xCheck() > 190)
	{
		standard.enemyCoor->setX(standard.enemyCoor->xCheck() - 3.0f*SpeedModifier());
	}
	else
	{
		standard.setCoor();
		baseHp--;
	}

	// If the 2 ships crash into each other

	if (m_shipX >= standard.enemyCoor->xCheck() - 45 &&
		m_shipX <= standard.enemyCoor->xCheck() + 45 &&
		m_shipY >= standard.enemyCoor->yCheck() - 45 &&
		m_shipY <= standard.enemyCoor->yCheck() + 45)
	{
		standard.setCoor();
		shipHp--;
	}


	// exit the application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
	{
		quit();
	}
}
void TestGame::draw()
{
	this->clearScreen();
 	renderer->setCameraPos(m_cameraX, m_cameraY);
	renderer->begin();

	// Draws the player ship

	renderer->setUVRect(0, 0, 1, 1);
	renderer->drawSprite(m_shipTexture, m_shipX, m_shipY, 50, 50, 4.71239, 1);
					  
	// Indicates portal location	
	renderer->drawSprite(m_portal, 1230, 360, (720/108)*m_portal->getWidth(), 920);

	//Create a loop that will print each bullet on the screen, avoiding the nullptr

	if (bulletClub.length() > 0)
	{
		linkedListIterator<Bullet> current = bulletClub.begin();

		for (int i=0;i<=bulletClub.length();i++)
		{
			Bullet a = *current;
			renderer->drawSprite(m_bulletTexture, a.position->xCheck(), 
				a.position->yCheck(), 0, 0, m_rot, 2);//Juan added

			++current;
		}
	}

	//// Base indicator

	renderer->drawSprite(m_base, -175,360,720,720,4.71239,0);

	//// Enemy Sprite
	renderer->drawSprite(m_basicEnemy, standard.enemyCoor->xCheck(), 
		standard.enemyCoor->yCheck(), 45, 45, 1.57f, 0);//Juan added

	//Lives Display


	if (shipHp > 0)
	{
		renderer->drawSprite(m_shipTexture, 200, 695, 25, 25, 0, 0);
	}
	if (shipHp > 1)
	{
		renderer->drawSprite(m_shipTexture, 250, 695, 25, 25, 0, 0);
	}
	if (shipHp > 2)
	{
		renderer->drawSprite(m_shipTexture, 300, 695, 25, 25, 0, 0);
	}

	//Base HP Display

	if (baseHp == 5)
	{
		renderer->drawText(m_font, "Base: 5", 1000, 700, 0);
	}
	
	if (baseHp == 4)
	{
		renderer->drawText(m_font, "Base: 4", 1000, 700, 0);
	}

	if (baseHp == 3)
	{
		renderer->drawText(m_font, "Base: 3", 1000, 700, 0);
	}

	if (baseHp == 2)
	{
		renderer->drawText(m_font, "Base: 2", 1000, 700, 0);
	}

	if (baseHp == 1)
	{
		renderer->drawText(m_font, "Base: 1", 1000, 700, 0);
	}

	//GAME OVER
	if (shipHp <= 0 || baseHp <= 0)
	{
		renderer->drawSprite(m_gameOver, 630, 360, 1300, 720, 0, 0);
		renderer->drawText(m_subtlety, "(Press ESC to exit the game)", 480, 50, 0);
	}


	renderer->end();
}
```
**UnorderedLinkList.h**
```c++
#pragma once
#include "LinkedList.h"


////THIS IS A PLACEHOLDER FOR POSSIBLE CHANGES TO THE LINKLIST CODE

template <class T>
class UnorderedLinkedList : public LinkedListType<T>
{
public:
	bool search(const T& searchVal)const
	{
		Node<T>*currPlace = this->first;

		if (currPlace->mData == searchVal)
		{
			return true;
		}
		else if (currPlace->mNext == nullptr)
		{
			return false;
		}
		else
		{
			currPlace = currPlace->mNext;
		}
	}


	void insertFirst(const T& newVal)
	{
		Node<T>*newNode = new Node<T>{ newVal };
		if (this->isEmptyList() == true)
		{
			this->first = newNode;
			this->last = newNode;
			this->last->mNext = nullptr;
		}
		newNode->mNext = this->first;
		this->first = newNode;
		count++;
	}


	void insertLast(const T&newVal)
	{
		Node<T>*newNode = new Node<T>{ newVal };
		if (this->isEmptyList() == true)
		{
			this->first = newNode;
		}
		this->last = newNode;
		this->last->mNext = nullptr;
		count++;
	}


	void deleteNode(const T& target)
	{
		Node<T>*currCheck = new Node<T>;
		currCheck = this->first;
		while (currCheck->mData != target )
		{
			if (currCheck->mNext != nullptr)
			{
				currCheck = currCheck->mNext;
				continue;
			}
			break;
		}
		if (currCheck->mData == target)
		{
			Node<T>* holdUp = new Node<T>;
			holdUp = currCheck->mNext;
			currCheck->mNext = holdUp->mNext;
			delete holdUp;
			count--;
		}
	}
};
```
**Vector2D.h**
```c++
#pragma once

class Vector2D
{
protected:
	float yCoor;
	float xCoor;
public:

	//Gives the x and y coordinates difinition
	void setY(float yVal)
	{
		yCoor = yVal;
	}
	void setX(float xVal)
	{
		xCoor=xVal;
	}


	//Checks the x and y coordinates, since they are protected
	float yCheck()
	{
		return yCoor;
	}
	float xCheck()
	{
		return xCoor;
	}sssss
	
};
```
**main.cpp**
```c++
#include "TestGame.h"
int main() {
	
	// allocation
	auto app = new TestGame();

	// initialise and loop
	app->run("AIE", 1280, 720, false);

	// deallocation
	delete app;

	return 0;
}
```
