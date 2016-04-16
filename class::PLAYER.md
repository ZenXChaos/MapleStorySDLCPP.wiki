## PLAYER class - Inherits `class::SPRITE`

Handles everything directly related to the player. Movement, animation, life, etc...


#### Properties

	SDL_Rect player_pos[10]; //Player position
	SDL_Rect sprites_idle_left[10]; //Holds idle_left animations
	SDL_Rect sprites_idle_right[10]; //Holds idle_right animations
	SDL_Rect sprites_idle_front[10]; //Holds idle_front animations
	SDL_Rect sprites_idle_back[10]; //Holds idle_back animations

	SDL_Rect sprites_walk_front[10]; //Holds walk_front animation
	SDL_Rect sprites_walk_back[10]; //Holds walk_back animation
	SDL_Rect sprites_walk_left[10]; //Holds walk_left animation
	SDL_Rect sprites_walk_right[10]; //Holds walk_right animation


	int player_state_index = 0; //Player State : Index, Keep track of current state

	vector<PLAYER_ANIM*> anims; //List of animations

	PLAYER_STATES states; //Player States handled by state machine.

#### Functions

	void displayPlayer(int frame, SDL_Surface*surface) //Draws the player_animation to the screen
	void addAnimation(SDL_Rect* clip, int row, int cnt) //Add an animation to the list

--

### `void addAnimation(SDL_Rect* clip, int row, int cnt, int w, int h)`
####`SDL_Rect* clip`
#####`The actual animation clip. IE: sprites_walk_left`

####`int row`
#####`In the animation sprite-sheet, what row is the anim-set?`

####`int count`
#####`How many frames are in the anim-set?`

####`int w`
#####`How wide is the frame in pixels`

####`int h`
#####`How tall is the frame in pixels`

---

### `void displayPlayer(int frame, SDL_Surface*surface)`
####`int frame`
#####`Frame number`

####`SDL_Surface* surface`
#####`Main Surface`

---

#### Example: Adding a new animation to the animation list

1. Create the anim-set container

	`SDL_Rect myName[10]; //Add to class::PLAYER`

2. Load it's animations

	//myName = anim-set variable
	//row=2
	//num_frames=9
	//width=64
	//height=64
	addAnimation(myName, 2, 9, 64, 64); // Add to PLAYER() constructor (class::PLAYER)

Finally, add it to the state machine in `PLAYER::displayPlayer()`

	case 2:
		SDL_BlitSurface(sprite_image, &myName[static_cast<int>(frame)], surface, player_pos);
		break;


	