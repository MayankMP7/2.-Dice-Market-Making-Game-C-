# 2.-Dice-Market-Making-Game-C++

A C++ market-making simulation where players quote bid-ask prices on uncertain dice outcomes while interacting with random and informed trading bots. Explores fair-value estimation, probability, bid-ask spreads, and adverse selection.





#include <algorithm>
#include <iostream>
#include <limits>
#include <random>
#include <string>
#include <vector>

struct Trade {
    std::string who;
    bool botBuys;
    double price;
    int round;
    double fair;
};

std::mt19937 rng(std::random_device{}());

double uniform01() {
    return std::uniform_real_distribution<double>(0.0, 1.0)(rng);
}

bool readQuote(double& bid, double& ask) {
    while (true) {
        std::cout << "Enter bid and ask (e.g. 9 12): ";
        if (std::cin >> bid >> ask) {
            if (bid < ask) return true;
            std::cout << "Bid must be lower than ask.\n";
        } else {
            if (std::cin.eof()) return false;
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            std::cout << "Please enter two numbers.\n";
        }
    }
}

std::vector<Trade> runBots(double bid, double ask, double fair,
                           double insiderValue, int round) {
    std::vector<Trade> out;

    bool buys = uniform01() < 0.5;
    double cost = buys ? ask - fair : fair - bid;
    if (uniform01() < 1.0 - cost / 4.0)
        out.push_back({"Random bot", buys, buys ? ask : bid, round, fair});

    if (insiderValue > ask)
        out.push_back({"Insider", true, ask, round, fair});
    else if (insiderValue < bid)
        out.push_back({"Insider", false, bid, round, fair});

    std::shuffle(out.begin(), out.end(), rng);
    return out;
}

bool playGame(double& pnl) {
    std::uniform_int_distribution<int> roll(1, 6);
    int dice[3] = {roll(rng), roll(rng), roll(rng)};
    std::vector<Trade> trades;
    int seen = 0;

    for (int shown = 0; shown < 3; ++shown) {
        std::cout << "\nRound " << shown + 1 << " of 3\n";
        double bid, ask;
        if (!readQuote(bid, ask)) return false;

        double fair = seen + 3.5 * (3 - shown);
        double insider = seen + dice[2] + 3.5 * (2 - shown);

        std::vector<Trade> now = runBots(bid, ask, fair, insider, shown + 1);
        if (now.empty()) std::cout << "No trade.\n";
        for (const Trade& t : now) {
            std::cout << (t.botBuys ? "A bot bought from you at "
                                    : "A bot sold to you at ")
                      << t.price << '\n';
            trades.push_back(t);
        }

        seen += dice[shown];
        std::cout << "Die " << shown + 1 << " shows " << dice[shown] << '\n';
    }

    std::cout << "\nTotal = " << seen << '\n';
    pnl = 0;
    for (const Trade& t : trades) {
        double result = t.botBuys ? t.price - seen : seen - t.price;
        pnl += result;
        std::cout << "Round " << t.round << ": " << t.who
                  << (t.botBuys ? " bought at " : " sold at ") << t.price
                  << " (fair " << t.fair << "), your result " << result << '\n';
    }
    std::cout << "Game profit/loss: " << pnl << '\n';
    return true;
}

int main() {
    std::cout << "Quote the total of three hidden dice. "
                 "One bot is random, one has seen die 3.\n";
    double total = 0, pnl = 0;
    char again = 'y';
    while (again == 'y' || again == 'Y') {
        if (!playGame(pnl)) break;
        total += pnl;
        std::cout << "Running total: " << total << "\nPlay again? (y/n): ";
        if (!(std::cin >> again)) break;
    }
}
