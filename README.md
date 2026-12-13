#include <stdio.h>

int main() {
    float distance, time, speed, calories;
    int choice;

    printf("=== CYCLING TRACKER ===\n");
    printf("1. Speed Calculate cheyali\n");
    printf("2. Calories Calculate cheyali\n");
    printf("Choice ivvu: ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("Distance (km lo) ivvu: ");
        scanf("%f", &distance);
        printf("Time (hours lo) ivvu: ");
        scanf("%f", &time);

        speed = distance / time;
        printf("\nNuvvu %.2f km/hr speed tho cycling chesav!", speed);

        if (speed > 25) {
            printf("\nWow! Pro cyclist la vunnav!");
        } else if (speed > 15) {
            printf("\nGood speed akka!");
        } else {
            printf("\nSlow ga vundi, konchem fast kotti!");
        }
    }
    else if (choice == 2) {
        printf("Time (minutes lo) ivvu: ");
        scanf("%f", &time);
        printf("Weight (kg lo) ivvu: ");
        scanf("%f", &distance); // ikkada weight ni distance variable lo store chesam

        // Formula: Calories = Time * 8.0 * Weight / 60
        calories = time * 8.0 * distance / 60;
        printf("\nNuvvu %.2f Calories burn chesav!", calories);
    }
    else {
        printf("Wrong choice!");
    }

    return 0;
}