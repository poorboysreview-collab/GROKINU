import pygame
import sys
import math
try:
    import imageio
    imageio_available = True
except ImportError:
    imageio_available = False

# Initialize Pygame
pygame.init()

# Screen settings
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Tai Chi & Qigong Demonstrator with Shifu Avatar")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
GRAY = (200, 200, 200)
BLUE = (0, 0, 255)
SKIN = (245, 200, 150)
NAVY = (0, 0, 100)
GRAY_ROBE = (100, 100, 100)

# Fonts
font_title = pygame.font.SysFont(None, 48)
font_button = pygame.font.SysFont(None, 36)
font_text = pygame.font.SysFont(None, 24)

# Full data for sections
tai_chi_forms = [
    {"name": "1. Preparation", "desc": "Stand with feet together, arms at sides, relax and focus on breathing."},
    {"name": "2. Beginning", "desc": "Raise arms forward and up, then lower them while stepping into a stance."},
    {"name": "3. Ward Off, Left", "desc": "Shift weight left, circle left arm to ward off."},
    {"name": "4. Ward Off, Right", "desc": "Similar to left, but on the right side."},
    {"name": "5. Roll Back", "desc": "Draw energy back with arms while shifting weight."},
    {"name": "6. Press", "desc": "Press forward with both hands from the chest."},
    {"name": "7. Push", "desc": "Extend arms forward in a pushing motion."},
    {"name": "8. Single Whip", "desc": "Extend one arm out, hook the hand, shift into a wide stance."},
    {"name": "9. White Crane Spreading Wings", "desc": "Raise one arm high, lower the other, like wings opening."},
    {"name": "10. Brush Knee and Twist Step", "desc": "Brush knee with one hand while stepping and pushing with the other."},
    {"name": "11. Single Whip", "desc": "Repeat the single whip motion."},
    {"name": "12. Fist Under Elbow", "desc": "Position fist under elbow in a defensive stance."},
    {"name": "13. Repulse Monkey", "desc": "Step back while waving arms to 'repulse'."},
    {"name": "14. Slanting Flying", "desc": "Diagonal arm sweep while stepping."},
    {"name": "15. Cloud Hands", "desc": "Wave hands like clouds in a circular motion."},
    {"name": "16. Snake Creeps Down", "desc": "Squat low, extend one leg, arms flowing down."},
    {"name": "17. Golden Rooster Stands on One Leg", "desc": "Balance on one leg, raise knee and arm."},
    {"name": "18. Kick with Heel", "desc": "Extend heel kick forward."},
    {"name": "19. Punch Ears with Both Fists", "desc": "Double fist strike to imaginary ears."},
    {"name": "20. Cannon Fist", "desc": "Explosive punch with fajin (bursting energy)."},
    {"name": "21. Closing", "desc": "Bring feet together, lower arms, return to preparation."}
]

eight_brocades = [
    {"name": "1. Pressing Up to the Heavens with Two Hands", "desc": "Stand with feet shoulder-width. Interlace fingers, palms up, raise arms overhead while inhaling, press up as if lifting the sky. Lower while exhaling. Regulates the Triple Warmer and balances energy."},
    {"name": "2. Drawing the Bow and Letting the Arrow Fly", "desc": "In horse stance, mimic drawing a bow left and right—extend one arm forward (arrow), pull the other back (bow). Strengthens kidneys, lower body, back, hips, legs, knees, and ankles."},
    {"name": "3. Separating Heaven and Earth", "desc": "Raise one hand overhead (palm up), press the other down (palm down), then switch. Stimulates stomach, eases liver and spleen, opens chest for deeper breathing."},
    {"name": "4. Wise Owl Gazes Backward", "desc": "Gently turn head left and right, looking over shoulder. Releases neck and eye tension, heals internal injuries, nourishes organs, improves vitality, and relieves back pain."},
    {"name": "5. Big Bear Turns from Side to Side", "desc": "In low horse stance, hands on thighs, twist waist to glance back left and right. Regulates heart and lungs, removes excess heat, increases life force and energy."},
    {"name": "6. Punching with an Angry Gaze", "desc": "In horse stance, punch forward alternately with fierce eyes. Strengthens and revitalizes the liver, builds courage and fortitude."},
    {"name": "7. Touching the Toes then Bending Backward", "desc": "Bend forward to touch toes, then arch back with hands on lower back. Stimulates yin meridians and governing vessel, stretches spine, strengthens back muscles, improves blood flow to brain."},
    {"name": "8. Shaking the Body", "desc": "Bounce on toes, shaking body gently. Draws earth energy through feet, enhances balance and stability."}
]

animal_frolics = [
    {"name": "Tiger - Raising Paw", "desc": "Spread fingers, raise palms up (inhale), lower (exhale). Expand chest up, contract down. Eyes follow hands. Builds finger strength and coordinates breathing."},
    {"name": "Tiger - Seizing Prey", "desc": "Extend arms forward, spine straight. Seize on empty stance, use Qi from Dantian to fingertips. Adjust depth for comfort."},
    {"name": "Deer - Colliding", "desc": "Rotate waist fully, stretch convex side. Heel firm on ground for rotation. Inhale raising hands, exhale rotating. Strengthens waist, nourishes kidneys."},
    {"name": "Deer - Running", "desc": "Shift weight back with internal force, extend arms to bow stance. Inhale stepping forward, exhale forming bow. Improves Qi circulation in spine."},
    {"name": "Bear - Rotating Waist", "desc": "Lift waist/abdomen up (inhale), drop down (exhale). Prevents lumbar strains, improves stomach/spleen function, massages digestive system for indigestion relief."},
    {"name": "Bear - Swaying", "desc": "Contract lateral muscles to lift leg, drop heavily for tremor to hips. Strengthens hips/lower limbs, improves balance."},
    {"name": "Crane - Stretching", "desc": "Contract neck/shoulders/hips stretching arms out, relax lowering. Protrude chest in backward bow. Improves lung capacity, alleviates bronchitis symptoms, stimulates meridians."},
    {"name": "Crane - Flying", "desc": "Expand chest stretching arms. Inhale raising, exhale lowering. Promotes respiration, massages heart/lungs, improves blood oxygenation."}
]

# Keyframes (angles in degrees: 0 down, 90 forward, 180 up; negative for left/back)
tai_chi_keyframes = [
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 0, 'right_arm_angle': 0, 'left_leg_angle': 0, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': -5, 'right_arm_angle': 5, 'left_leg_angle': -3, 'right_leg_angle': 3}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 0, 'right_arm_angle': 0, 'left_leg_angle': 0, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 90, 'left_leg_angle': -20, 'right_leg_angle': 20},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 45, 'right_arm_angle': 45, 'left_leg_angle': -10, 'right_leg_angle': 10}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': -10, 'body_end_y': 0, 'left_arm_angle': 45, 'right_arm_angle': 0, 'left_leg_angle': -30, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': -10, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': 0, 'left_leg_angle': -30, 'right_leg_angle': 0}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 10, 'body_end_y': 0, 'left_arm_angle': 0, 'right_arm_angle': 45, 'left_leg_angle': 0, 'right_leg_angle': 30},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 10, 'body_end_y': 0, 'left_arm_angle': 0, 'right_arm_angle': 135, 'left_leg_angle': 0, 'right_leg_angle': 30}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 90, 'left_leg_angle': -10, 'right_leg_angle': 10},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': -45, 'right_arm_angle': -45, 'left_leg_angle': 10, 'right_leg_angle': -10}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 45, 'right_arm_angle': 45, 'left_leg_angle': 0, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 90, 'left_leg_angle': -20, 'right_leg_angle': 20}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 90, 'left_leg_angle': -20, 'right_leg_angle': 20},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 120, 'right_arm_angle': 120, 'left_leg_angle': -30, 'right_leg_angle': 30}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': -20, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': -45, 'left_leg_angle': -40, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': -20, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': -45, 'left_leg_angle': -40, 'right_leg_angle': 0}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 180, 'right_arm_angle': 0, 'left_leg_angle': 0, 'right_leg_angle': 30},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': -45, 'left_leg_angle': 0, 'right_leg_angle': 30}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 10, 'body_end_y': 0, 'left_arm_angle': -45, 'right_arm_angle': 90, 'left_leg_angle': 0, 'right_leg_angle': 40},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 10, 'body_end_y': 0, 'left_arm_angle': -90, 'right_arm_angle': 120, 'left_leg_angle': 0, 'right_leg_angle': 40}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': -20, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': -45, 'left_leg_angle': -40, 'right_leg_angle': 0},
     {'head_x': 0, 'head_y': -100, 'body_end_x': -20, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': -45, 'left_leg_angle': -40, 'right_leg_angle': 0}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 45, 'right_arm_angle': -90, 'left_leg_angle': -20, 'right_leg_angle': 20},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': -90, 'left_leg_angle': -20, 'right_leg_angle': 20}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': 45, 'left_leg_angle': 30, 'right_leg_angle': -30},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 0, 'left_leg_angle': 30, 'right_leg_angle': -30}],
    [{'head_x': 0, 'head_y': -100, 'body_end_x': 20, 'body_end_y': 0, 'left_arm_angle': 135, 'right_arm_angle': -45, 'left_leg_angle': -10, 'right_leg_angle': 40},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 20, 'body_end_y': 0, 'left_arm_angle': 180, 'right_arm_angle': -90, 'left_leg_angle': -10, 'right_leg_angle': 40}],
    [{' hacerlo: head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 90, 'right_arm_angle': 90, 'left_leg_angle': -20, 'right_leg_angle': 20},
     {'head_x': 0, 'head_y': -100, 'body_end_x': 0, 'body_end_y': 0, 'left_arm_angle': 45, 'right_arm_angle': 135, 'left_leg_angle': -20, 'right_leg_angle': 20},
     {'head_x': 0, 'head_y': -100, 'body_end_x

System: * Today's date and time is 01:33 PM PDT on Monday, October 20, 2025.# GROKINU
