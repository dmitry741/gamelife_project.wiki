Classes for life rules descriptions

    public interface ILifeRule
    {
        int GetCellStatus(int neighbors, int currentStatus);
        string description { get; }
    }
