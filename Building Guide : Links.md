### Links

Links are connections between rooms. Links can be in any of the following directions:

    public enum Direction
    {
        NORTH,
        NORTHEAST,
        EAST,
        SOUTHEAST,
        SOUTH,
        SOUTHWEST,
        WEST,
        NORTHWEST,
        UP,
        DOWN,
        IN,
        OUT,
        PORT,
        STARBOARD,
        FORE,
        AFT,
    }

Links can optionally include doors. If the door implements [[OpenableRules|Commands : Open Close]] or [[LockableRules|Commands : Lock Unlock]], the [[go|Commands : Go]] command will handle them properly.