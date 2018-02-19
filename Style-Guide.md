Below is sample Unity C# code following the proper style. The comments explain each style (not the code, like a normal comment).

This style guide will be fully enforced when pull requesting to the master branch. Any pull requests to the master branch that violate this Style Sheet will be rejected. Development branch violations will be flagged as needing fixes. Other branches will not be enforced in any way, shape, or form.
```csharp
//In general, keep a limit of one statement per line.
//Also, limit extra space between lines to 1 line inside of any method.
//If a variable has an access qualifier (public, private, ect), implicit or explicit, the name uses UpperCamelCase.
//Exception is in simple structs where the variable names make sense to be lower.
//Method local variables always use lowerCamelCase.

//Using statements are kept at the top of the script file.
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

//All code in Gamesword Legacy must be wrapped in the GS namespace
//Use nested namespaces for specific complex systems
//namespace GS.Networking
namespace GS
{
    //Opening braces always start on a new line.
    
    //Classes are named with PascalCase.
    public class GameSword : MonoBehaviour
    {
        //Use #region to outline sections of code
        #region Events

        //Public Events are listed first. Static before instance

        //Delegate names are arbitrary since they are only used for events.
        public delegate void GameSwordDelegate1(float arg1, int arg2);
        public delegate void GameSwordDelegate2();
        
        //Event variables always start with "Event" and then use a proper event name.
        public static event GameSwordDelegate2 EventShieldHealthIsLow;

        //Do NOT use the "On" event convention. Use "On" only if it actually has contextual meaning
        public static event GameSwordDelegate2 EventOnTheGround; //Good
        public static event GameSwordDelegate1 EventGCOLightsTurnedON; //Also Good
        public static event GameSwordDelegate2 EventOnStriking; //BAD
        public static event GameSwordDelegate2 EventOnOutOfMagic; //Also BAD

        //Events don't have to be static
        public event GameSwordDelegate2 EventOutOfMagic;

        //For Event Interfacer Classes (not this example class), use the module name after the "Event" word
        public event GameSwordDelegate2 EventInputStrikeButtonPressed; //"Input" is the module name
        public event GameSwordDelegate2 EventFeedbackRumble; //"Feedback" is the module name
        #endregion

        #region Public Fields
        //public member variables are listed second. Also PascalCase. Avoid prefixes except for where mentioned otherwise they will look wrong in the inspector.
        public float AttackFlashAmplitude;
        public int FireHitsCount;

        //Use C# attributes to keep the inspector clean.
        [Header("Collision Parameters")]
        [Tooltip("The number of red stars that show up when this object gets hit by a collider in shield mode.")]
        public float StarsRed;
        [Tooltip("The number of red stars that show up when this object gets hit by a collider in shield mode.")]
        public float StarsBlue;

        [Space(10)]
        public float Bounceback;
        //Predefined template values are allowed.
        public float ShieldHealth = 100f;

        [Range(0f, 100f)]
        public float MeterCharge = 0f;

        //Use a leading k for values that should not change during runtime.
        public int kBloodDecalTextureResolution = 1024;


        //Use a leading underscore for any reference to an external object not exclusively owned by the current overarching object that does not follow the leading k condition.
        //(So the Princess and the GameSword compose the overarching Player object, and as such do not need leading underscores).
        public Stats SwordStats; //Assuming Stats is a custom asset assigned in the editor, this one is exclusively owned by the Sword.
        public Princess kPrincess; //Part of the overarching object. Also follows leading k rule.
        public Transform kLightingBoltStrikePointCursor; //The cursor is a separate entity that can be moved and placed independently, but is set once in the editor for use by the Game Sword
        public Enemy _TargetedEnemy;

        #endregion

        #region Properties
        //Properties follow public fields.

        //Auto Properties use the same naming conventions as fields.
        //Only two cases are allowed for using auto-properties.
        
        //Case 1: public get, private set
        public int NumHitsOnEnemy { get; private set; }

        //Case 2: calculated get only
        public float HitRating
        {
            get
            {
                return 2 * HitRating + 2 * Random.value;
            }
        }

        //For all other property use cases, use a backing field.
        //Backing fields start with m_ or s_ depending on whether they are a normal or static field.
        float m_Dirtiness;
        public float Dirtiness
        {
            get
            {
                return m_Dirtiness;
            }
            set
            {
                if (value >= 0f && value <= 100f)
                {
                    UpdateMaterialDirtiness(value);
                    m_Dirtiness = value;
                }
            }
        }

        static int s_ComboRecord;
        public static int ComboRecord
        {
            get
            {
                return s_ComboRecord;
            }
            set
            {
                if (value > s_ComboRecord)
                {
                    s_ComboRecord = value;
                }
            }
        }


        //Use attributes to expose to editor
        [SerializeField]
        float m_Glow;
        public float Glow
        {
            get
            {
                return m_Glow;
            }
            set
            {
                if (value >= 0)
                {
                    m_Glow = value;
                }
            }
        }

        #endregion

        #region Protected, Private and static fields.
        //Protected, Private and static fields follow properties. They use the exact same naming conventions as public fields.
        //However, unique prefixes are allowed.
        int myBladeID; //Capital or lower case m for a "my" prefix is arbitrary.
        private float x_FirePower; //"private" keyword is optional.
        protected string SecretCodeName; //No prefix on this variable.

        #endregion

        #region Enums, Structs, Constants, and Nested Classes
        //These all follow the fields and properties.
        //Enums, Structs, and Nested Classes are PascalCase

        //enums can be a single line. There is no spec for values of an enum as one must specify the enum type to access a value.
        enum ElementType { Fire, Water, Lighting, Darkness}
        //enums can also be multiline.
        enum Mode
        {
            AttackMode,
            ShieldMode,
            StandbyMode
        }

        //struct example
        //Case on struct members does not matter as long as all members follow a convention.
        struct PhysicsStats
        {
            public float Bendiness;
            public float Mass;
            public float Volume;
            public float Stickiness;
        }

        //Constants use ALL_UPPERCASE_WITH_UNDERSCORES
        const string GAME_SWORD_NAME = "Game Sword";
        #endregion

        #region Unity Callbacks
        //Unity callbacks are the first methods aside from properties in the file.
        //Only include callbacks that are implemented.
        void Start()
        {
            NumHitsOnEnemy = 0;
        }

        #endregion

        #region Member Functions (AKA Methods)
        //Use Pascal Case
        void Reset()
        {
            //local variables use camelCase
            Vector3 position = transform.position;
            position.z = 0;
            transform.position = position;
        }

        //By typing three forward slashes above a function in Visual Studio, you'll create a doxygen block.
        //These are required for all large public methods

        /// <summary>
        /// Triggers the lightning element projectile attack.
        /// </summary>
        /// <param name="power">The strength of the attack in percentage. Max power is 100f.</param>
        public void FireLighting(float power, Transform _Target)
        {
            float damage = 0;
            
            //Input arguments use camelCase for pass by value and a leading _underscore for pass by reference.
            for (int z = _Target.position.z + 100; z > _Target.position.z; z--)
            {
                --power; //Does not matter where the ++ or -- operators go.
                //operators always have spaces around them.
                damage += damage / power + power * power / x_FirePower;
            }
        }

        #endregion

        #region Event Triggers
        //The last types of methods listed are Event Triggers. The only purpose of these methods are to safely trigger events.
        //Methods start with "Call" and then use the event name.
        public void CallEventShieldHealthIsLow()
        {
            if (EventShieldHealthIsLow != null)
                EventShieldHealthIsLow();
        }

        public void CallEventGCOLightsTurnedOn(float brightness, int lightMask)
        {
            if (EventGCOLightsTurnedON != null)
                EventGCOLightsTurnedON(brightness, lightMask);
        }


        #endregion
    }
}
```