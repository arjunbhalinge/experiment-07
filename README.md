#include <stdio.h>

int teamscore(int *runs) {
    if (*runs == 0) {
        return 0;
    } else {
        int temp = *runs;
        runs--;
        return temp + teamscore(runs);
    }
}

int main() {

    int scores[10];
    int *runs = &scores[9];
    int i;

    for (i = 0; i < 10; i++) {
        printf("Enter the player's runs %d:\n", i + 1);
        scanf("%d", &scores[i]);
    }

    int result = teamscore(runs);
    printf("Team total score: %d\n", result);

    return 0;
}
